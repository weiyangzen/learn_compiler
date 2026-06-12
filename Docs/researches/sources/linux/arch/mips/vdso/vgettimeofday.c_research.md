# Research: sources/linux/arch/mips/vdso/vgettimeofday.c

## Purpose
Provides the exported MIPS vDSO time entry points and forwards them to the generic compat or native vDSO time helpers depending on ABI.

## Important APIs/Data Structures
- function `__vdso_clock_gettime()` calling `__cvdso_clock_gettime32`
- function `__vdso_gettimeofday()` calling `__cvdso_gettimeofday`
- function `__vdso_clock_getres()` calling `__cvdso_clock_getres_time32`
- function `__vdso_clock_gettime64()` calling `__cvdso_clock_gettime`
- function `__vdso_clock_getres_time64()` calling `__cvdso_clock_getres`
- function `__vdso_clock_gettime()` calling `__cvdso_clock_gettime`
- function `__vdso_clock_getres()` calling `__cvdso_clock_getres`

## Control Flow
- Top-level execution visible in this file follows the function order: `__vdso_clock_gettime()` -> `__cvdso_clock_gettime32`; `__vdso_gettimeofday()` -> `__cvdso_gettimeofday`; `__vdso_clock_getres()` -> `__cvdso_clock_getres_time32`; `__vdso_clock_gettime64()` -> `__cvdso_clock_gettime`; `__vdso_clock_getres_time64()` -> `__cvdso_clock_getres`; `__vdso_clock_gettime()` -> `__cvdso_clock_gettime`; `__vdso_gettimeofday()` -> `__cvdso_gettimeofday`.

## Dependencies
- Included headers: `linux/time.h`, `linux/types.h`, `vdso/gettime.h`.

## Integration Points
- This file integrates by being compiled into the active architecture image and referenced by neighboring platform code.

## Risks
- Behavior is configuration-dependent, so uncommon ABI or SoC combinations can diverge from the best-tested path.
- vDSO code must preserve userspace ABI, ELF shape, and relocation-free constraints simultaneously, so even minor cleanups can break old toolchains or loaders.

## Test/Build Signals
- There are no local tests in the file; the main signals are successful compilation, link, and target-platform bring-up.
