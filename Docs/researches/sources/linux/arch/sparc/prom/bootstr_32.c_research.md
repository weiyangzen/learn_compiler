# Research: sources/linux/arch/sparc/prom/bootstr_32.c

## Purpose
Fetches and caches the SPARC32 PROM boot argument string across PROM version differences.

## Important APIs/Data Structures
- Main entry point: `prom_getbootargs()`.
- Local state: `barg_buf` and the one-shot `fetched` flag.

## Control Flow
- On first call, the function either walks the PROM V0 `argv[]` array and concatenates arguments manually or copies the PROM V2 or V3 bootargs string.
- Subsequent calls return the cached buffer to avoid instability after bootloader patching.

## Dependencies
- Depends on global PROM state such as `prom_vers`, `romvec`, and `asm/oplib.h` helpers.

## Integration Points
- Used during early command-line acquisition on SPARC32 before generic boot-argument plumbing takes over.

## Risks
- The manual V0 concatenation has fixed buffer limits and silent truncation behavior, so long firmware argument strings can be clipped.

## Test/Build Signals
- Runtime signal is a stable cached boot command line regardless of later PROM argument mutation.
