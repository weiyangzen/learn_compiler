# Research: sources/linux/arch/sparc/vdso/vdso32/vclock_gettime.c

## Purpose
Builds the compat 32-bit SPARC vDSO time wrapper by reconfiguring preprocessor state and reusing the common SPARC vDSO clock implementation.

## Important APIs/Data Structures
- Defines `BUILD_VDSO32` and, on SPARC64 kernels, temporarily rewrites config macros before including `../vclock_gettime.c`.

## Control Flow
- The file is a preprocessor shim: it forces 32-bit build assumptions and then compiles the shared implementation with the compat ABI selected.

## Dependencies
- Depends entirely on the common `vclock_gettime.c` wrapper and the vDSO build flags that compile this source for 32-bit output.

## Integration Points
- Produces the compat userspace time-call entry points compiled into the 32-bit vDSO image.

## Risks
- The correctness of this file depends on the macro shimming staying aligned with the expectations inside the included common implementation.

## Test/Build Signals
- Build signal is a 32-bit vDSO object with the compat symbols and structures selected instead of the native 64-bit ABI.
