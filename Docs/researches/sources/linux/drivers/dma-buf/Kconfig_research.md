# Research: sources/linux/drivers/dma-buf/Kconfig

## Purpose
Defines the configuration surface for the DMA-BUF subsystem, including sync-file support, debug checks, selftests, userland heaps, and userspace-facing helper drivers.

## Important APIs/data structures
- `config SYNC_FILE`: explicit synchronization via fence-backed file descriptors.
- `config SW_SYNC`: debug/testing sync-object implementation.
- `config UDMABUF`: userspace memfd-to-dmabuf helper.
- `config DMABUF_DEBUG`: importer validation/debug checks.
- `config DMABUF_SELFTESTS`: selftest module build.
- `menuconfig DMABUF_HEAPS`: userland DMA-BUF heap framework gate.
- `source "drivers/dma-buf/heaps/Kconfig"`: imports heap-specific options.

## Control flow
There is no runtime control flow. Configuration selections determine which implementation files in `drivers/dma-buf/Makefile` are linked and whether optional facilities such as heaps, sync-file ioctls, or selftests are compiled.

## Dependencies
- `DMA_SHARED_BUFFER`, `DEBUG_FS`, `MEMFD_CREATE`, `MMU`, and `DMA_CMA` through subordinate options.
- Heap-specific Kconfig content under `drivers/dma-buf/heaps`.

## Integration points
- Feeds the DMA-BUF Makefile and heap Makefile.
- Enables optional user-visible APIs like `/dev/dma_heap/*` and sync-file based synchronization.
- Controls whether debug-only safety wrappers and selftest modules exist in the build.

## Risks
- Several options expose testing or powerful userspace primitives (`SW_SYNC`, `UDMABUF`), so configuration hygiene matters.
- `DMABUF_DEBUG` can materially change importer-visible behavior by wrapping SG tables to catch misuse.

## Test/build signals
- Build signal: `CONFIG_DMABUF_SELFTESTS` should produce the `dmabuf_selftests` object/module.
- Build signal: `CONFIG_DMABUF_HEAPS` should pull in `dma-heap.o` and the `heaps/` subtree.
- Runtime signal: selected options govern whether sync-file ioctls and heap character devices are present.
