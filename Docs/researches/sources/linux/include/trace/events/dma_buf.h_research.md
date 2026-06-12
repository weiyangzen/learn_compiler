# Research: sources/linux/include/trace/events/dma_buf.h

## Purpose
This header defines `dma_buf` tracepoints for dma-buf lifecycle, mmap, attachment, detach, fd export, and fd lookup operations. The tracepoints let graphics, media, and other shared-buffer subsystems follow a buffer by exporter name, size, inode number, attachment pointer, device name, and file descriptor.

## Important APIs/data structures
The trace contracts use `struct dma_buf`, `struct dma_buf_attachment`, `struct device`, and integer file descriptors. Three event classes are declared: `dma_buf` for buffer-only events, `dma_buf_attach_dev` for attach/detach events, and `dma_buf_fd` for fd-related events. Defined events are `dma_buf_export`, `dma_buf_mmap_internal`, `dma_buf_mmap`, `dma_buf_put`, `dma_buf_dynamic_attach`, `dma_buf_detach`, `dma_buf_fd`, and `dma_buf_get`.

## Control flow
The common buffer event snapshots `dmabuf->exp_name`, `dmabuf->size`, and `dmabuf->file->f_inode->i_ino`. Attach events additionally copy `dev_name(dev)`, store the attachment pointer, and record whether the attachment is dynamic. `dma_buf_fd` is conditionally emitted only when `fd >= 0`, while `dma_buf_get` records the supplied fd unconditionally through the fd event class.

## Dependencies
The file includes `<linux/dma-buf.h>` and `<linux/tracepoint.h>`. It relies on dma-buf file backing, inode access, `dev_name()`, and trace string helpers.

## Integration points
The events are intended for dma-buf core paths such as export, file descriptor installation and lookup, attach/detach, and mmap operations. They integrate with ftrace/perf under the `dma_buf` system and help correlate buffer sharing across drivers and devices.

## Risks
Tracepoints assume `dmabuf`, `dmabuf->file`, and `dmabuf->file->f_inode` are valid at assignment time. Attachment tracing records raw kernel pointers, which are useful for correlation but sensitive and subject to pointer-printing policy. Missing or unstable exporter names reduce cross-driver readability.

## Test/build signals
Compilation validates the dma-buf struct fields and event prototypes. Runtime signals include enabling `dma_buf:*`, exporting a buffer, passing it through fd APIs, attaching/detaching it to devices, and mapping it. The conditional fd event should be checked with both successful and failed fd installation paths.
