# Research: sources/linux/include/uapi/linux/dma-buf.h

## Purpose
This header defines userspace ioctls for shared DMA buffer file descriptors. It covers CPU access synchronization, assigning debug names, and bridging implicit dma-buf fences with explicit `sync_file` file descriptors.

## Important APIs/data structures
`struct dma_buf_sync` contains a `flags` bitmask for `DMA_BUF_IOCTL_SYNC`. Valid access bits are `DMA_BUF_SYNC_READ`, `DMA_BUF_SYNC_WRITE`, and `DMA_BUF_SYNC_RW`; phase is represented by `DMA_BUF_SYNC_START` or `DMA_BUF_SYNC_END`.

`struct dma_buf_export_sync_file` returns a sync-file `fd` for current dma-buf fences, using read/write flags to select read-like or write-like waits. `struct dma_buf_import_sync_file` imports a sync-file `fd` into the dma-buf as a read or write fence. `DMA_BUF_SET_NAME`, `DMA_BUF_SET_NAME_A`, and `DMA_BUF_SET_NAME_B` preserve historical 32-bit and 64-bit ioctl-number compatibility for setting names.

## Control flow
For CPU mmap access, userspace calls `DMA_BUF_IOCTL_SYNC` with START and read/write flags before touching memory, then calls it again with END and the same access flags after finishing. For explicit synchronization interop, userspace exports a sync_file snapshot before submitting work, makes its rendering or media work wait on that fd, then imports the completion sync_file into the dma-buf so implicit consumers observe the fence.

## Dependencies
The header includes `linux/ioctl.h` for ioctl encoding and `linux/types.h` for fixed-width UAPI types. It relies on dma-buf, sync_file, mmap, poll, and driver-specific synchronization behavior outside this file.

## Integration points
This ABI is used by graphics, camera, display, accelerator, and media stacks that share buffers across drivers. It connects implicit synchronization users, such as traditional graphics or V4L2 pipelines, with explicit APIs such as Vulkan through export and import sync-file ioctls.

## Risks
`DMA_BUF_IOCTL_SYNC` only handles cache coherency and does not serialize other CPU or device access. Userspace must provide its own locking or explicit wait discipline to avoid races between fence export, work submission, and fence import. Name-setting ioctl numbers are intentionally awkward due to Android ABI history, so compatibility wrappers must choose the right macro.

## Test/build signals
Build checks should include the header in both 32-bit and 64-bit userspace test code. Runtime tests should mmap a dma-buf and bracket access with START and END, verify invalid sync flags are rejected, and test export/import sync_file flows with read and write fence semantics.
