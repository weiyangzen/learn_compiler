# Research: sources/linux/drivers/dma-buf/heaps/Makefile

## Purpose
Defines the heap-backend object list for the DMA-BUF heap subsystem.

## Important APIs/data structures
- `obj-$(CONFIG_DMABUF_HEAPS_SYSTEM) += system_heap.o`
- `obj-$(CONFIG_DMABUF_HEAPS_CMA) += cma_heap.o`

## Control flow
No runtime control flow exists. Kbuild includes the selected backend translation units according to heap-specific Kconfig choices.

## Dependencies
- `CONFIG_DMABUF_HEAPS_SYSTEM`
- `CONFIG_DMABUF_HEAPS_CMA`

## Integration points
- Connects the generic heap framework in `dma-heap.c` to the concrete allocators in `system_heap.c` and `cma_heap.c`.

## Risks
- Backend presence is purely config-driven; there is no local safeguard against enabling a backend on hardware where it is not useful.

## Test/build signals
- Build signal: enabling each heap symbol should add exactly the corresponding object file.
- Runtime signal: compiled backends are expected to self-register via `module_init()`.
