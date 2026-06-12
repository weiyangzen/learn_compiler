# Research: sources/linux/drivers/comedi/comedi_buf.c

## Purpose
This file implements Comedi's asynchronous ring-buffer backend. It allocates page-backed or DMA-coherent buffers, manages reference-counted mappings for `mmap`, tracks producer/consumer indices, performs optional sample munging, and exports read/write helper APIs for low-level drivers and core file operations.

## Important APIs/Data Structures
- `struct comedi_buf_map` owns the page list, DMA metadata, and a `kref`.
- `comedi_buf_alloc()` / `comedi_buf_reset()` manage buffer lifecycle and counters.
- `comedi_buf_map_from_subdev_get()`, `comedi_buf_map_access()`, and `comedi_buf_is_mmapped()` support VMA integration.
- Producer-side APIs: `comedi_buf_write_alloc()`, `comedi_buf_write_free()`, `comedi_buf_write_samples()`.
- Consumer-side APIs: `comedi_buf_read_n_available()`, `comedi_buf_read_alloc()`, `comedi_buf_read_free()`, `comedi_buf_read_samples()`.
- `comedi_buf_munge()` applies per-subdevice format conversion unless `CMDF_RAWDATA` is set.

## Control Flow
- Allocation starts with `comedi_buf_map_alloc()`, which creates page metadata and either DMA-coherent pages or normal reserved pages.
- Buffer resize frees the previous map, installs the new one under `s->spin_lock`, and updates `prealloc_bufsz`.
- Writers reserve space, copy or DMA-fill data, free the written region, and possibly trigger munging before data becomes readable.
- Readers observe `munge_count`, reserve readable bytes, copy them out, and free the region back to the writer.
- `_comedi_inc_scan_progress()` and event bits such as `COMEDI_CB_BLOCK`/`COMEDI_CB_OVERFLOW` connect buffer progress to async-command state in the core.

## Dependencies
- Core Comedi types from `<linux/comedi/comedidev.h>` and internal declarations from `comedi_internal.h`.
- VM/page allocation, optional DMA APIs, and memory barriers for producer/consumer ordering.

## Integration Points
- Used directly by `comedi_fops.c` for read/write/mmap flows.
- Exported symbols let hardware drivers move sample data into or out of async buffers without reimplementing ring-buffer logic.
- Buffer maps retain a reference to `dev->hw_dev` when DMA-backed, tying buffer lifetime to the hardware device.

## Risks
- Correctness depends on subtle count ordering plus `smp_mb()/smp_rmb()/smp_wmb()` barriers.
- `comedi_buf_is_mmapped()` blocks resizing while VMAs exist; user mappings can therefore pin buffer layouts for long periods.
- Overflow handling truncates writes and sets async error events rather than failing immediately, so callers must propagate `comedi_event()` correctly.

## Test/Build Signals
- Numerous helper functions are exported with `EXPORT_SYMBOL_GPL`, indicating intended reuse and making link-time coverage visible.
- DMA support is conditional on `CONFIG_HAS_DMA`; non-DMA builds explicitly reject DMA-backed async buffers.
