# Research: sources/linux/drivers/cache/starfive_starlink_cache.c

## Purpose
This file registers nonstandard cache-maintenance callbacks for StarFive’s Starlink cache controller so noncoherent DMA can perform range clean, invalidate, and clean+invalidate operations through controller MMIO.

## Important APIs/Data Structures
- Global MMIO pointer: `starlink_cache_base`.
- Completion helper: `starlink_cache_flush_complete()`.
- DMA maintenance callbacks: `starlink_cache_dma_cache_wback()`, `starlink_cache_dma_cache_invalidate()`, `starlink_cache_dma_cache_wback_inv()`.
- Registration structure: `starlink_cache_ops`.
- Init hook: `starlink_cache_init()`.

## Control Flow
- `arch_initcall(starlink_cache_init)` finds the DT node, reads `cache-block-size`, verifies it is aligned to the controller’s 64-byte maintenance granularity, maps the register block, publishes the block size through `riscv_cbom_block_size`, declares noncoherent support, and registers the cache ops.
- Each DMA callback writes start and end physical addresses into the controller, issues a memory barrier, programs the desired mode into the control register, and then polls until the controller clears the enable bit.

## Dependencies
- OF node matching and `of_iomap()`.
- RISC-V noncoherent DMA framework.
- 64-bit MMIO helpers (`writeq`, `readq_poll_timeout_atomic`) and 64-bit platform requirement from Kconfig.

## Integration Points
- The RISC-V DMA subsystem invokes the registered callbacks for noncoherent mappings.
- DT must describe a `starfive,jh8100-starlink-cache` node and provide `cache-block-size`.
- The driver also sets `riscv_cbom_block_size`, affecting broader noncoherent-cache handling.

## Risks
- The driver assumes the hardware consumes `[start, end]` as a half-open range expressed by writing `paddr` and `paddr + size`; semantic drift in the IP would break flush coverage.
- Poll timeout is long but still finite; a stuck controller only generates a warning, not recovery.
- Global state again implies a single controller instance.

## Test/Build Signals
- Build signal: enabled by `CONFIG_STARFIVE_STARLINK_CACHE` and registered by `arch_initcall`.
- Boot signal: init succeeds only if DT block size is present and aligned.
- Runtime signal: DMA coherency should improve on noncoherent StarFive systems once callbacks are active.
- Failure signal: timeout warning from `starlink_cache_flush_complete()` indicates controller failure or wedged hardware.
