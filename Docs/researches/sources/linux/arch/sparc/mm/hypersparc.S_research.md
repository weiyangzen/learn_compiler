# Research: sources/linux/arch/sparc/mm/hypersparc.S

## Purpose
Supplies HyperSPARC-specific cache, TLB, and block page clear/copy routines in hand-written assembly. The file is the low-level backend for SRMMU cache/TLB operations on that CPU family.

## Important APIs/Data Structures
- Exported cache/TLB routines: `hypersparc_flush_cache_all`, `hypersparc_flush_cache_mm`, `hypersparc_flush_cache_range`, `hypersparc_flush_cache_page`, `hypersparc_flush_page_to_ram`, `hypersparc_flush_page_for_dma`, `hypersparc_flush_sig_insns`, `hypersparc_flush_tlb_all`, `hypersparc_flush_tlb_mm`, `hypersparc_flush_tlb_range`, `hypersparc_flush_tlb_page`.
- Initialization helper: `hypersparc_setup_blockops`.
- Private block routines: `hypersparc_bzero_1page`, `hypersparc_copy_1page`.
- Uses many ASI-based flush operations and SRMMU context register accesses.

## Control Flow
- Cache routines choose between whole-cache, whole-user-space, page-range, or page-specific flush strategies based on input size and context validity.
- TLB routines temporarily switch MMU context, flush the requested scope, and restore the previous context register.
- `hypersparc_setup_blockops` copies optimized instruction sequences into generic `bzero_1page` and `__copy_1page` locations, then flushes the I-cache so the patched code becomes executable.
- The block clear/copy loops are highly unrolled to satisfy instruction-count constraints documented in comments.

## Dependencies
- Includes SPARC ptrace/PSR/ASI/page/pgtable headers and `<linux/init.h>`.
- Depends on global cache geometry symbols such as `vac_cache_size` and `vac_line_size`, plus generic block-op symbols patched at init time.

## Integration Points
- Selected indirectly through the SPARC32 cache/TLB backend configuration built by `mm/Makefile`.
- Integrates with generic page-copy and page-clear entry points by self-patching them at boot.

## Risks
- Self-modifying setup code and ASI-heavy flush sequences are extremely hardware-specific.
- Performance comments indicate instruction-count sensitivity; seemingly innocent refactors can break timing assumptions or functionality.

## Test/Build Signals
- Built for SPARC32 as one of several cache/TLB backend objects.
- Important runtime signals are correct cache coherence after page copy/clear, proper TLB invalidation, and successful installation of patched block operations.
