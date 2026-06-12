# Research: sources/gcc/libsanitizer/tsan/tsan_ppc_regs.h

## Purpose
This header assigns symbolic register numbers for PowerPC general-purpose, floating-point, and vector registers. It exists to support PowerPC assembly code without repeating raw numeric operands.

## Important APIs/data structures
- Macros `r0` through `r31` map GPR names to indices.
- Macros `f0` through `f31` map floating-point register names to indices.
- Macros `v0` through `v31` map vector register names to indices.

## Control flow
There is no runtime control flow. The header is consumed at assembly time so that PPC assembly sources can use symbolic names in save/restore sequences and register metadata.

## Dependencies
This file is standalone and does not include any headers. It is pure preprocessor data.

## Integration points
`tsan_rtl_ppc64.S` includes this header and uses the register-number macros while emitting `_setjmp`/`__sigsetjmp` save logic for nonvolatile state.

## Risks
The main risk is drift from the ABI or assembler expectations. Because these are simple integer macros, any typo silently rewrites register operands in assembly and would be difficult to diagnose at the C++ level.

## Test/build signals
The file has no guards or validation of its own. Successful use is indirectly signaled by successful PowerPC assembly of `tsan_rtl_ppc64.S` and by correct save/restore behavior in setjmp interceptor paths.
