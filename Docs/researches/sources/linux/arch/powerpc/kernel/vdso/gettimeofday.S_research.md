# Research: sources/linux/arch/powerpc/kernel/vdso/gettimeofday.S

## Purpose
This file provides the assembly vDSO entry points for time-related APIs such as `gettimeofday`, `clock_gettime`, `clock_getres`, and `time`, adapting PowerPC calling conventions to the shared C vDSO helpers.

## Important APIs/Data Structures
- Macro `cvdso_call` handles stack setup, LR/TOC save-restore, datapage lookup, and return-code adaptation.
- Exported symbols include `__kernel_gettimeofday`, `__kernel_clock_gettime`, `__kernel_clock_getres`, `__kernel_time`, plus 32-bit-only time64 variants.
- The datapage pointer is passed to C helpers in either `r5` or `r4` depending on the call shape.

## Control Flow
Each symbol is a thin instantiation of `cvdso_call`: set up frames, fetch the vDSO time datapage, branch to the corresponding C helper, then restore registers and convert helper return semantics. `__kernel_time` is special-cased to return the time value directly rather than errno-style status.

## Dependencies
- C helpers in `vgettimeofday.c`.
- Shared vDSO time-data layout and macros for datapage discovery.
- ABI-specific stack/TOC conventions.

## Integration Points
- Exposed to user-space libc/runtime code as fast-path time functions.
- Depends on the kernel-maintained vvar/datapage mapping installed by `vdso.c`.

## Risks
- These entry points sit directly on the user/kernel ABI boundary; register placement, error conversion, and 32/64-bit symbol selection must remain stable.
- The special handling for `time()` means not all wrappers follow the same return convention.

## Test/Build Signals
- Exported selectively by the 32-bit and 64-bit linker scripts.
- Effective validation is through user-space time calls returning correct results without trapping.
