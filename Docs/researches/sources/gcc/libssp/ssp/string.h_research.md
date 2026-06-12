# Research: sources/gcc/libssp/ssp/string.h

## Purpose
Provides fortify-layer replacements for memory and string operations by redefining common libc functions to checked builtins and inline helper wrappers.

## Important APIs/data structures
- Rebinds `memcpy`, `memmove`, `mempcpy`, `memset`, `bcopy`, `bzero`, `strcpy`, `stpcpy`, `strncpy`, `strcat`, and `strncat`.
- Uses `__ssp_bos0` for raw-byte destinations and `__ssp_bos` for string destinations.
- Defines inline helpers like `__memcpy_ichk`, `__strcpy_ichk`, and `__strncat_ichk` that always invoke the checked builtin form.

## Control flow
Each macro first checks whether GCC knows the destination object size. If it does, the macro calls the matching `__builtin___*_chk` with that bound. If not, it still routes through an inline helper that recomputes object size at the call site, ensuring the compiler gets another chance to optimize or diagnose. The BSD aliases `bcopy` and `bzero` are expressed in terms of the `memmove` and `memset` checked builtins.

## Dependencies
Depends on `ssp.h`, the next system `<string.h>`, GCC object-size and checked builtins, and runtime fallback symbols from the matching `*-chk.c` files when libc lacks builtin-backed implementations.

## Integration points
This header connects compiler object-size analysis to the runtime wrappers in `memcpy-chk.c`, `memmove-chk.c`, `mempcpy-chk.c`, `memset-chk.c`, `stpcpy-chk.c`, `strcat-chk.c`, `strcpy-chk.c`, `strncat-chk.c`, and `strncpy-chk.c`. It is the largest surface area where user code is transparently rewritten into fortify calls.

## Risks
Macro redefinitions can interact poorly with nonstandard code, preexisting libc fortify headers, or compilers that only partially support the expected builtins. Safety also depends on whether `__ssp_bos`/`__ssp_bos0` accurately model the true destination object, especially for subobjects and alias-heavy code.

## Test/build signals
Build-time signals include successful preprocessing with `include_next` and builtin availability. Runtime or compiler tests should confirm that bounded calls map to checked symbols and that obvious constant-size overruns are either rejected at compile time or abort through `__chk_fail()` at runtime.
