# Research: sources/linux/arch/riscv/mm/dma-noncoherent.c

## Purpose
Provides architecture DMA cache-maintenance routines for non-coherent RISC-V devices.

## Important APIs/data structures
- Internal cache operations `arch_dma_cache_wback()`, `..._inv()`, and `..._wback_inv()`.
- Public hooks `arch_sync_dma_for_device()`, `arch_sync_dma_for_cpu()`, `arch_dma_prep_coherent()`, `arch_setup_dma_ops()`.
- Global `dma_cache_alignment` and flag `noncoherent_supported`.

## Control flow
- Each cache operation first prefers registered platform-specific callbacks, then falls back to generic CMO operations based on `riscv_cbom_block_size`.
- Device-side sync chooses writeback, invalidate, or flush behavior based on DMA direction and whether CPU-side post-DMA invalidation is expected.
- CPU-side sync invalidates after device writes when required.
- Setup warns if device noncoherency is requested but block-size/alignment/platform support looks inconsistent.

## Dependencies
- Generic DMA direct/map ops, cacheflush block sizes, optional nonstandard cache-op registry, and `ALT_CMO_OP`.

## Integration points
- Called by the generic DMA API on non-coherent RISC-V platforms.
- Depends on cache-op registration from `cache-ops.c` and CBO block-size discovery from `cacheflush.c`.

## Risks
- Cache maintenance policy is platform-sensitive; wrong clean/invalidate choice causes silent data corruption.
- Warnings taint the kernel for known out-of-spec cache-alignment/block-size mismatches rather than preventing use.

## Test/build signals
- Built only under `CONFIG_RISCV_DMA_NONCOHERENT`.
- Runtime signal is correct DMA data visibility for TO/FROM/BIDIRECTIONAL transfers on noncoherent hardware.
