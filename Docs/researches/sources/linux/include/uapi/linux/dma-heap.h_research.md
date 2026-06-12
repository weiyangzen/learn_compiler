# Research: sources/linux/include/uapi/linux/dma-heap.h

## Purpose
This header defines the userspace allocation ABI for DMA-BUF heaps. A process opens a heap device and issues one ioctl to allocate a dma-buf from that heap.

## Important APIs/data structures
`struct dma_heap_allocation_data` carries allocation length, returned dma-buf `fd`, requested fd flags, and heap flags. `DMA_HEAP_IOCTL_ALLOC` is an `_IOWR` ioctl using magic `H`. `DMA_HEAP_VALID_FD_FLAGS` allows `O_CLOEXEC` plus access mode bits, while `DMA_HEAP_VALID_HEAP_FLAGS` is currently zero.

## Control flow
Userspace opens a heap device, initializes `dma_heap_allocation_data` with the requested `len`, `fd_flags`, and zero `heap_flags`, then calls `DMA_HEAP_IOCTL_ALLOC`. On success the kernel writes a dma-buf file descriptor to `fd`, and userspace can pass that fd to dma-buf consumers.

## Dependencies
The header includes `linux/ioctl.h` and `linux/types.h`. It uses open-file flags such as `O_CLOEXEC` and `O_ACCMODE`, so consumers must include the standard headers that define those constants before or alongside this header in userspace builds.

## Integration points
The allocation result is a dma-buf fd, so it integrates directly with `dma-buf.h`, mmap, poll, sync_file operations, media devices, display devices, GPU drivers, and any subsystem that imports dma-buf handles.

## Risks
All heap flags are currently invalid, so nonzero `heap_flags` should be expected to fail. Large `len` values and access flags need validation by callers to avoid accidental resource exhaustion or incompatible fd modes. The header guard still uses the older `_UAPI_LINUX_DMABUF_POOL_H` name, which can surprise code searching by `dma_heap`.

## Test/build signals
Compile tests should include this header with normal userspace file flag definitions available. Runtime tests should allocate from a known heap with `O_CLOEXEC`, verify the returned fd is valid, and verify that nonzero heap flags or invalid fd flags are rejected.
