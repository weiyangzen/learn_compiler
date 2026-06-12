# Research: sources/linux/kernel/dma/debug.h

## Purpose
`debug.h` is the internal declaration layer for DMA API debugging hooks. It exposes real function prototypes when `CONFIG_DMA_API_DEBUG` is enabled and compiles all hooks away as empty inline functions otherwise.

## Important APIs and Data Structures
The header declares or stubs hooks for:
- Physical mapping and unmapping: `debug_dma_map_phys()` and `debug_dma_unmap_phys()`.
- Scatter-gather mapping and unmapping: `debug_dma_map_sg()` and `debug_dma_unmap_sg()`.
- Coherent allocation/free: `debug_dma_alloc_coherent()` and `debug_dma_free_coherent()`.
- Single and SG sync validation for CPU/device directions.
- Noncoherent page allocation/free hooks.

## Control Flow
There is no runtime control flow in the header except for compile-time selection. With debug enabled, callers link to `debug.c`. Without debug enabled, every hook is an inline no-op, eliminating runtime overhead and dependencies.

## Dependencies
The prototypes depend on kernel DMA types such as `struct device`, `phys_addr_t`, `dma_addr_t`, `struct scatterlist`, `struct page`, and DMA direction values supplied by included callers.

## Integration Points
Generic DMA mapping implementation files include this header to instrument map/unmap/sync/allocation paths without carrying `#ifdef CONFIG_DMA_API_DEBUG` checks at every call site. `debug.c` provides the real implementations.

## Risks
Callers must pass consistent metadata to the hooks; the debug layer can only detect mismatches if map and unmap paths use equivalent type, size, direction, SG count, and address information. Because disabled builds compile hooks to no-ops, bugs found only by DMA API debug may disappear from normal testing.

## Test/Build Signals
Two build configurations are important: with `CONFIG_DMA_API_DEBUG=y`, references must resolve to `debug.c`; with it disabled, callers should compile with no debug object and no extra runtime code. Runtime signals are covered by `debug.c` when enabled.
