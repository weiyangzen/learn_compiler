# Research: sources/gcc/libgomp/config/nvptx/time.c

## Purpose
Implements OpenMP timing APIs on NVPTX using the GPU cycle counter.

## Important APIs/Data Structures
- Global `double __nvptx_clocktick` is set by host plugin code.
- `omp_get_wtime()` reads `%clock64` and scales by `__nvptx_clocktick`.
- `omp_get_wtick()` returns `__nvptx_clocktick`.

## Control Flow
- `omp_get_wtime` is a direct assembly read of the 64-bit device clock register followed by multiplication.
- `omp_get_wtick` is a trivial getter.

## Dependencies
- Includes `libgomp.h`.
- Depends on host-side initialization of `__nvptx_clocktick`.

## Integration Points
- Exposes standard OpenMP timing calls inside device code.
- Couples device timing to plugin-provided knowledge of the GPU clock period.

## Risks
- `%clock64` is a cycle counter, not necessarily globally synchronized across devices or power states.
- If the host fails to initialize `__nvptx_clocktick`, timing results collapse to zero.

## Test/Build Signals
- Build signal is PTX support for `mov.u64 ... %clock64`.
- Runtime signal is non-zero `omp_get_wtick` and monotonic `omp_get_wtime` on device.
