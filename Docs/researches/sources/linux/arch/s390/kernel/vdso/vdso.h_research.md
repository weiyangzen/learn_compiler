# Research: sources/linux/arch/s390/kernel/vdso/vdso.h

## Purpose
- Declares the s390 vDSO C entry points shared across vDSO implementation files.

## Important APIs and Data Structures
- Function prototypes for `__s390_vdso_getcpu`, `__s390_vdso_gettimeofday`, `__s390_vdso_clock_gettime`, `__s390_vdso_clock_getres`, and `__kernel_getrandom`.
- Includes `vdso/datapage.h` so implementations share the generic vDSO data-page definitions.

## Control Flow
- Header only; no runtime control flow.

## Dependencies
- Generic vDSO datapage declarations and the matching assembly wrappers/linker exports.

## Integration Points
- Included by `getcpu.c`, `vdso_generic.c`, and `vgetrandom.c`, and its prototypes must stay aligned with wrapper assembly that calls these symbols.

## Risks
- Prototype drift would break ABI glue between C implementations and assembly wrappers.

## Test/Build Signals
- Compilation of the vDSO objects is the main signal; mismatched declarations would fail build or produce calling-convention bugs.
