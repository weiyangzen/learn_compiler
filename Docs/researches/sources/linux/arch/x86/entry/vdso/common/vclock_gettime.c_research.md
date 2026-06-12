# Research: sources/linux/arch/x86/entry/vdso/common/vclock_gettime.c

## Purpose
Provides the shared x86 vDSO implementations of fast time-related user APIs: `gettimeofday`, `time`, `clock_gettime`, and `clock_getres`, with both native 64-bit and 32-bit compatibility entrypoints.

## Important APIs/Data Structures
Important exported functions are `__vdso_gettimeofday`, `__vdso_time`, `__vdso_clock_gettime`, `__vdso_clock_gettime64`, `__vdso_clock_getres`, and `__vdso_clock_getres_time64`, plus their weak public aliases. The real logic comes from the included `lib/vdso/gettimeofday.c`, which provides helpers such as `__cvdso_gettimeofday`, `__cvdso_time`, and `__cvdso_clock_gettime`.

## Control Flow
Each wrapper is thin: it forwards to the common `__cvdso_*` implementation matching the current ABI’s time structure widths. Compile-time conditionals choose whether `clock_gettime`/`clock_getres` operate on native `__kernel_timespec` values or legacy `old_timespec32` structures.

## Dependencies
Depends on generic vDSO timekeeping code from `lib/vdso/gettimeofday.c`, kernel time type definitions, and the build-time ABI defines set by the vDSO Makefiles. Thin wrapper files in `vdso32/` and `vdso64/` include this shared source directly.

## Integration Points
This file is the common implementation body behind both x86 32-bit and 64-bit vDSO clock interfaces. The linker scripts decide which symbols are exported to user space, and process setup code maps the finished image near vvar/vclock pages that the common logic reads.

## Risks
Most risk lives in the included generic code, but this wrapper still governs ABI correctness. Exporting the wrong alias or selecting the wrong structure width would break libc expectations or cause silent time-structure corruption for compat processes.

## Test/Build Signals
Build signals are successful inclusion into both 32-bit and 64-bit image builds with the expected symbol set. Runtime signals are correct fast-path `clock_gettime/gettimeofday/time` behavior from user space and proper fallback behavior when the common vDSO logic cannot satisfy a request.
