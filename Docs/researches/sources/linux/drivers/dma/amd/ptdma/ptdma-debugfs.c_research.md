# Research: sources/linux/drivers/dma/amd/ptdma/ptdma-debugfs.c

## Purpose
`ptdma-debugfs.c` provides human-readable runtime inspection for PTDMA and AE4-backed PTDMA devices. It exposes global device info, interrupt statistics, and per-queue statistics under the DMAengine debugfs root.

## Important APIs/Data Structures
- Show functions:
  - `pt_debugfs_info_show()`
  - `pt_debugfs_stats_show()`
  - `pt_debugfs_queue_show()`
- Setup entry point:
  - `ptdma_debugfs_setup()`
- Uses `struct pt_device`, `struct pt_cmd_queue`, and `struct ae4_device`.

## Control Flow
- `ptdma_debugfs_setup()` exits early if debugfs is unavailable.
- It always creates top-level `info` and `stats` files under `pt->dma_dev.dbg_dev_root`.
- For AE4 devices, it iterates all AE4 command queues, creates one debugfs directory per queue (`qN`), and exposes queue stats there.
- For classic PTDMA, it creates a single `q/stats` file.
- Info reporting branches on `pt->ver == AE4_DMA_VERSION` to print either multi-queue AE4 topology or single-queue PTDMA topology.

## Dependencies
- Debugfs and seq-file.
- PTDMA and AE4 internal headers.
- DMAengine debug root setup performed elsewhere during dmaengine registration.

## Integration Points
- Called from `pt_core_init()` for PTDMA and from `ae4_core_init()` for AE4.
- Consumes counters maintained by interrupt and queue processing paths.

## Risks
- Assumes `pt->dma_dev.dbg_dev_root` is available after DMAengine registration.
- Queue stats are intentionally shallow; for AE4, the per-queue file prints a single interrupt register snapshot rather than a richer queue dump.

## Test/Build Signals
- `EXPORT_SYMBOL_GPL(ptdma_debugfs_setup)` makes it callable from AE4 code.
- Runtime success is visible through created debugfs files and updated counter output.
