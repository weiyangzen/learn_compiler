# Research: sources/linux/arch/s390/kernel/vdso/vdso_generic.c

## Purpose
- Adapts the generic vDSO gettimeofday/clock_gettime/clock_getres implementation to s390 symbol names exported by the architecture’s wrapper layer.

## Important APIs and Data Structures
- Includes `lib/vdso/gettimeofday.c`, which provides `__cvdso_gettimeofday`, `__cvdso_clock_gettime`, and `__cvdso_clock_getres`.
- Thin wrappers `__s390_vdso_gettimeofday`, `__s390_vdso_clock_gettime`, and `__s390_vdso_clock_getres`.

## Control Flow
- Each wrapper simply forwards to the corresponding generic `__cvdso_*` helper and returns its result.

## Dependencies
- Generic vDSO time implementation and the data-page layout it expects.

## Integration Points
- Assembly wrappers publish these functions as `__kernel_*` exports to userspace.
- `time.c` seeds the vDSO time data consumed by the included generic implementation.

## Risks
- Minimal locally; most behavior depends on the generic implementation and the correctness of the s390 data-page/time setup.

## Test/Build Signals
- vDSO time fast paths working at runtime are the effective validation.
