# Research: sources/linux/include/vdso/datapage.h

## Purpose
This header defines the vDSO/VVAR data-page ABI shared between kernel writers and userspace vDSO readers for timekeeping, RNG state, optional architecture data, and page layout.

## Important APIs/Data Structures
Important definitions include clock masks (`VDSO_HRES`, `VDSO_COARSE`, `VDSO_RAW`, `VDSO_AUX`), clocksource slots (`CS_HRES_COARSE`, `CS_RAW`), `vdso_timestamp`, `vdso_clock`, `vdso_time_data`, `vdso_rng_data`, hidden user symbols, kernel pointers, architecture data sizing, and `enum vdso_pages`.

## Control Flow
The kernel updates VVAR pages using sequence counters. vDSO userspace code reads `vdso_clock` data, converts cycles to times, or uses namespace offset pages and RNG generation/readiness state.

## Dependencies
It depends on Linux types, UAPI bits/time, vDSO alignment/bits/cache/page/time helpers, and optional architecture headers for time or arch data.

## Integration Points
It integrates with generic vDSO gettime/getrandom implementations, linker scripts through assembly symbol macros, time namespaces, and architecture VVAR mapping code.

## Risks
Layout is cross-ABI and used by 64-bit and compat code. Field reordering, cacheline changes, or page offset changes can break userspace vDSO. Sequence counter semantics must match `vdso/helpers.h`.

## Test/Build Signals
Signals include vDSO symbol/link success, correct VVAR page mapping, passing clock_gettime/gettimeofday tests, time namespace offset correctness, and RNG readiness/generation behavior.
