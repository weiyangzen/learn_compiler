# Research: sources/linux/arch/sparc/mm/swift.S

## Purpose
Implements MicroSparc-II cache and TLB maintenance primitives used by the Swift SRMMU backend.

## Important APIs/Data Structures
- Flush entry points include `swift_flush_cache_all()`, `swift_flush_cache_mm()`, `swift_flush_cache_range()`, `swift_flush_cache_page()`, `swift_flush_page_for_dma()`, `swift_flush_page_to_ram()`, `swift_flush_sig_insns()`, `swift_flush_tlb_all()`, `swift_flush_tlb_mm()`, `swift_flush_tlb_range()`, and `swift_flush_tlb_page()`.
- Uses SRMMU register offsets, `WINDOW_FLUSH`, and ASIs such as `ASI_M_FLUSH_PAGE`, `ASI_M_FLUSH_CTX`, and `ASI_M_FLUSH_PROBE`.

## Control Flow
- Cache flush routines choose between whole-cache and per-page behavior, often switching into the target context before issuing ASI-based flush loops.
- DMA and page-to-RAM paths flush a whole page because Swift is virtually indexed/tagged and not I/O coherent.
- TLB paths either issue a global probe flush or temporarily install the target context and invalidate one page.

## Dependencies
- Consumed by `srmmu.c` through the `swift_ops` function table.
- Depends on SPARC PSR handling, MMU register definitions, and struct offsets from `asm-offsets.h`.

## Integration Points
- Supplies the concrete cache/TLB callbacks for systems where `get_srmmu_type()` selects Swift behavior.

## Risks
- Several code paths are guarded by comments about reliability and fallback choices, which indicates hardware sensitivity.
- Context switching inside interrupt-disabled assembly makes ordering and restore bugs particularly costly.

## Test/Build Signals
- Build signal is successful assembly of the ASI-specific loops.
- Runtime signals are stable cache/TLB flush behavior on Swift-class hardware and correct DMA/page alias handling.
