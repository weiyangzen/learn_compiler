# Research: sources/linux/drivers/media/platform/chips-media/wave5/wave5-helper.c

## Purpose
`wave5-helper.c` contains shared utility logic for Wave5 encoder and decoder front ends: state string conversion, instance cleanup/release, queue initialization, event subscription, format helpers, buffer return helpers, pixel-format sizing, and IRQ FIFO allocation.

## Important APIs/data structures
Public helpers include `state_to_str()`, `wave5_kfifo_alloc()`, `wave5_cleanup_instance()`, `wave5_vpu_release_device()`, `wave5_vpu_queue_init()`, `wave5_vpu_subscribe_event()`, `wave5_vpu_g_fmt_out()`, `wave5_find_vpu_fmt()`, `wave5_find_vpu_fmt_by_idx()`, `wave5_to_vpu_std()`, `wave5_return_bufs()`, and `wave5_update_pix_fmt()`. They operate on `struct vpu_instance`, `struct vpu_device`, `struct vpu_format`, V4L2 file handles, mem2mem contexts, vb2 queues, and V4L2 multi-planar formats.

## Control flow
Open paths allocate per-instance state and call helpers to initialize queues and FIFOs. Release paths call `wave5_vpu_release_device()`, which tears down the mem2mem context, removes the instance from the device list under mutex/spinlock protection, optionally sends a firmware close command, and then calls `wave5_cleanup_instance()`. Format paths use the lookup helpers to validate fourccs and `wave5_update_pix_fmt()` to clamp dimensions and populate bytesperline/sizeimage. Streamoff/error paths use `wave5_return_bufs()` to complete queued buffers with a given vb2 state.

## Dependencies
The file depends on `wave5-helper.h`, which includes the main Wave5 VPU type definitions. It uses V4L2 mem2mem, vb2 DMA-contig memory ops, V4L2 event/control helpers, kfifo, IDA allocation, list locking, and VDI memory cleanup routines.

## Integration points
The decoder and encoder front-end files share this helper layer to keep queue setup, event subscription, source-format reporting, and common cleanup behavior consistent. The hardware layer is indirectly involved through the close callback passed into `wave5_vpu_release_device()`.

## Risks
Release ordering is sensitive because IRQ handlers and threaded completion paths can inspect the instance list while userspace closes a file. `wave5_vpu_release_device()` explicitly uses both mutex and spinlock to cover that boundary. `wave5_cleanup_instance()` frees many resources and assumes per-instance allocations were either initialized or zeroed. `wave5_update_pix_fmt()` increases codec bitstream `sizeimage` using a default estimate, so callers must still respect firmware-specific buffer needs.

## Test/build signals
Build signals include successful linkage from decoder/encoder files to these helpers. Runtime signals include clean open/close cycles without leaks or list corruption, correct event subscription behavior, valid format enumeration/try/set results, and all queued buffers being returned on streamoff or error.
