# Research: sources/linux/kernel/dma/dummy.c

## Purpose
`dummy.c` defines DMA map operations for devices or architectures where DMA operations should always fail. It provides a complete `struct dma_map_ops` that rejects mmap, physical mappings, scatter-gather mappings, and DMA mask support.

## Important APIs and Data Structures
- `dma_dummy_ops` is the exported operations table.
- `dma_dummy_mmap()` returns `-ENXIO`.
- `dma_dummy_map_phys()` returns `DMA_MAPPING_ERROR`.
- `dma_dummy_map_sg()` returns `-EINVAL`.
- `dma_dummy_supported()` returns false.
- Unmap functions warn with `WARN_ON_ONCE(true)` because a successful map should never have occurred.

## Control Flow
All map-like calls fail immediately. Unmap calls do not attempt cleanup and instead warn once, indicating an impossible or inconsistent caller path. The operations table wires these functions into the generic DMA mapping layer when selected.

## Dependencies
The file depends on `linux/dma-map-ops.h` for `struct dma_map_ops`, DMA types, and mapping error constants.

## Integration Points
`kernel/dma/Makefile` builds this file under `CONFIG_ARCH_HAS_DMA_OPS`. Architecture or device setup can select `dma_dummy_ops` to explicitly disable DMA for a device.

## Risks
Any caller reaching unmap after a dummy map failure is a bug and will warn. Devices assigned these ops cannot use DMA, so drivers must handle mapping failures cleanly.

## Test/Build Signals
Build coverage requires `CONFIG_ARCH_HAS_DMA_OPS`. Runtime signals include deterministic map failures, `dma_supported()` returning false, mmap failure, and one-time warnings if unmap paths are incorrectly invoked.
