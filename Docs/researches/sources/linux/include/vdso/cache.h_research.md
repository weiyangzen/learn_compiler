# Research: sources/linux/include/vdso/cache.h

## Purpose
This header supplies cacheline-size and alignment definitions for generic vDSO structures.

## Important APIs/Data Structures
It includes architecture cache definitions, defaults `SMP_CACHE_BYTES` to `L1_CACHE_BYTES` if needed, and defines `____cacheline_aligned`.

## Control Flow
No runtime flow exists. The compiler applies the alignment attribute to selected vDSO data structures.

## Dependencies
It depends on `<asm/cache.h>` for `L1_CACHE_BYTES` or architecture-provided cache definitions.

## Integration Points
`vdso_time_data` uses `____cacheline_aligned` so frequently read time data starts on a cacheline boundary shared by kernel writers and user readers.

## Risks
Incorrect cacheline size can cause suboptimal layout or false sharing. Architecture headers must be available in vDSO build contexts.

## Test/Build Signals
Signals include successful per-architecture vDSO builds and layout checks that keep VVAR data correctly aligned.
