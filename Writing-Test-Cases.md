sandshrew ensures verification by testing equivalence between individual functions/primitives, rather than whole programs (see [Ramos, et Al., 2015](https://www.usenix.org/system/files/conference/usenixsecurity15/sec15-paper-ramos.pdf)).

Writing a test case is fairly flexible (no APIs), but should adhere to the follow C-pseudocode format:

```c
#include <my_lib.h>
#include <benchmark_lib.h>

/* sandshrew will parse out wrapper functions prepended with SANDSHREW_*,
 * and concretely execute them during SE runtime. Wrapper functions must:
 *
 *  1. Pass input and fixed len through arg1 and arg2 respectively
 *  2. Pass return value (sandshrew needs to reason with RAX)
 */

u8 SANDSHREW_benchmark_encrypt(in, len) {
    u8 out; 
    benchmark_encrypt(in, len, out);
    return out;
}


u8 SANDSHREW_my_encrypt(in, len) {
    return my_encrypt(in, len);
}


int main(int argc, char *argv[])
{
    /* sandshrew passes in symbolic input in argv[1] */
    symbolic_input = argv[1];

    /* get result from a benchmark primitive (ideally should be verified) */
    out1 = SANDSHREW_benchmark_encrypt(symbolic_input, 32, /* other args */);
    
    /* get result from the primitive being tested */
    out2 = SANDSHREW_my_encrypt(symbolic_input, 32, /* other args */);

    /* test for equivalence using strcmp (or strcmp ifunc). 
     * NOTE: implementation must use strcmp and abort for proper Manticore hooking and
     * instrumentation
     */
    if (strcmp(out1, out2) != 0)
        abort();
}
```

### Compiling

Once complete, compile the C file into a binary normally, passing in the appropriate header directories and linker flags.

```
$ gcc -g -m64 -Iinclude -o test1 test.c -llib1 -llib2
$ sandshrew --test test1 --debug
```