# Research: sources/linux/arch/arc/lib/memset-archs.S

## Purpose
Implements ARCv2-optimized `memset()` and `memzero()` with optional cache-friendly prefetch/preallocation behavior for 64-byte cache-line systems.

## Important APIs/Data Structures
- Exports `memset` and `memzero`.
- `PREALLOC_INSTR` and `PREFETCHW_INSTR` expand to real instructions only when `L1_CACHE_SHIFT == 6`.
- Supports LL64 and 32-bit store widths.

## Control Flow
- Returns early on zero length and uses a small-byte loop for short ranges.
- Aligns the destination to a 4-byte boundary, expands the fill byte to a 32-bit word, then bulk-fills 64-byte and 32-byte chunks.
- Uses `memzero` as a tail-call wrapper that rewrites arguments for `memset`.

## Dependencies
- Depends on ARCv2, cache geometry from `<asm/cache.h>`, and optional LL64 support.
- Assumes the prefetch/prealloc strategy is only safe for the cache-line sizes explicitly handled in comments.

## Integration Points
- Selected by `arch/arc/lib/Makefile` for ARCv2.
- Serves common kernel memory initialization paths.

## Risks
- Prefetch/prealloc assumptions are cache-line-size sensitive; extending to other geometries requires care.
- Alignment and bulk-loop math must preserve exact byte counts across short and large fills.

## Test/Build Signals
- Runtime tests should cover zero-length, short fills, misaligned destinations, and large fills crossing 32/64-byte thresholds.
- Build signal is correct assembly with and without LL64 and across cache-line configs.
