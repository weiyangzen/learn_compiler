# Research: sources/linux/drivers/dma-buf/Makefile

## Purpose
Defines the DMA-BUF subsystem build graph. It assembles the core buffer-sharing, fence, reservation, heap, sync, and selftest objects according to configuration.

## Important APIs/data structures
- Core object set:
  - `dma-buf.o`
  - `dma-fence.o`
  - `dma-fence-array.o`
  - `dma-fence-chain.o`
  - `dma-fence-unwrap.o`
  - `dma-resv.o`
  - `dma-buf-mapping.o`
- Optional objects gated by config:
  - `dma-heap.o`, `heaps/`
  - `sync_file.o`
  - `sw_sync.o`, `sync_debug.o`
  - `udmabuf.o`
- Selftest aggregate object `dmabuf_selftests.o`.

## Control flow
No runtime behavior exists. Kbuild always includes the core DMA-BUF pieces and conditionally links optional helpers and selftests based on Kconfig selections.

## Dependencies
- Kconfig symbols from `drivers/dma-buf/Kconfig`.
- The subtree-local heap Makefile for heap backends.

## Integration points
- Couples the shared buffer core with the fence and reservation subsystems that it relies on.
- Defines the test bundle by listing `selftest.o` plus the four `st-*` files.

## Risks
- The core object set is broad; regressions in one foundational file can affect multiple exported kernel APIs.
- Optional test code is grouped into one aggregate object, so selftest enablement increases linked surface area.

## Test/build signals
- Build signal: the core DMA-BUF objects should always be present when this directory is built.
- Build signal: `CONFIG_DMABUF_HEAPS`, `CONFIG_SYNC_FILE`, `CONFIG_SW_SYNC`, and `CONFIG_DMABUF_SELFTESTS` each add visible object deltas.
