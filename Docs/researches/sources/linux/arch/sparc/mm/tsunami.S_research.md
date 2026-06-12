# Research: sources/linux/arch/sparc/mm/tsunami.S

## Purpose
Provides fast MMU, cache, and block-copy primitives for MicroSparc-I/Tsunami systems.

## Important APIs/Data Structures
- Exports cache/TLB maintenance entry points such as `tsunami_flush_cache_all()`, `tsunami_flush_tlb_all()`, `tsunami_flush_tlb_page()`, and `tsunami_flush_sig_insns()`.
- Also exports `tsunami_copy_1page()` and `tsunami_setup_blockops()` for optimized page-copy patching.

## Control Flow
- Cache and TLB routines are short leaf paths that either clear whole caches or temporarily switch context and issue probe flushes.
- `tsunami_copy_1page()` mirrors one page with an unrolled `MIRROR_BLOCK` sequence.
- `tsunami_setup_blockops()` copies that routine over the generic `__copy_1page` implementation and then clears caches so the patched copy path becomes visible.

## Dependencies
- Uses SRMMU ASIs, page-size constants, and struct offsets.
- Selected indirectly by `srmmu.c` when Tsunami hardware is detected.

## Integration Points
- Supplies both cache/TLB callbacks and an optimized page-copy implementation for Tsunami-class systems.

## Risks
- The self-patching copy setup relies on exact code size and cache clearing, so instruction-layout changes are risky.
- These routines assume very specific MMU register and cache behavior from the target CPU.

## Test/Build Signals
- Build signal is successful assembly of the hand-unrolled copy sequence.
- Runtime signals include correct page copying after `tsunami_setup_blockops()` and consistent cache/TLB maintenance on Tsunami hardware.
