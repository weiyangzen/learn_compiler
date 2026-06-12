# Research: sources/linux/drivers/dma-buf/heaps/Kconfig

## Purpose
Defines heap-backend selections for the DMA-BUF heap framework, currently the buddy-allocator-backed system heap and the CMA-backed contiguous heap.

## Important APIs/data structures
- `config DMABUF_HEAPS_SYSTEM`
- `config DMABUF_HEAPS_CMA`

## Control flow
No runtime logic exists. Kconfig selections decide which backend objects are linked from `drivers/dma-buf/heaps/Makefile`.

## Dependencies
- `DMABUF_HEAPS` for both backends.
- `DMA_CMA` additionally for the CMA heap.

## Integration points
- Feeds the heap Makefile.
- Controls whether `/dev/dma_heap/system`, `/dev/dma_heap/system_cc_shared`, and CMA-backed heap devices can be registered at boot/module init.

## Risks
- The help text implies “say Y” guidance for common systems, so integrators may enable more heap surface than strictly required.

## Test/build signals
- Build signal: each symbol toggles one backend object.
- Runtime signal: selected backends should register heap device nodes through `dma_heap_add()`.
