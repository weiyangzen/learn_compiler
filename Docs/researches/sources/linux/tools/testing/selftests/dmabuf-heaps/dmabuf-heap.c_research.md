# Research: sources/linux/tools/testing/selftests/dmabuf-heaps/dmabuf-heap.c

## Purpose
Tests dma-buf heap allocation, mmap/sync, optional vgem import, zeroed allocations, ioctl structure compatibility, and expected allocation errors for every heap under /dev/dma_heap.

## Important APIs/Data Structures
Uses DMA_HEAP_IOCTL_ALLOC, DMA_BUF_IOCTL_SYNC, DRM_IOCTL_VERSION, DRM_IOCTL_PRIME_FD_TO_HANDLE, DRM_IOCTL_GEM_CLOSE, kselftest.h, dmabuf_heap_alloc variants, open_vgem/import_vgem_fd/close_handle, test_alloc_and_import(), test_alloc_zeroed(), test_alloc_compat(), and test_alloc_errors().

## Control Flow
main opens /dev/dma_heap, counts heaps for a KTAP plan of 11 tests per heap, then for each heap allocates and writes 1 MiB buffers, optionally imports into vgem, verifies new allocations are zeroed at 4 KiB and 1 MiB, tests older/newer ioctl struct sizes, and checks invalid fd/flags error paths.

## Dependencies
Requires /dev/dma_heap, one or more heap devices, dma-heap UAPI, mmap support, optional /dev/dri/cardN vgem for import coverage, and permission to open heap nodes.

## Integration Points
Built by the dmabuf-heaps Makefile and validates dma-heap ABI plus dma-buf synchronization/import behavior.

## Risks
The test leaks some descriptors on early return paths in test_alloc_and_import and can skip import if vgem is unavailable. Heap zeroing checks allocate many buffers and may stress small systems.

## Test/Build Signals
Exit KSFT_SKIP when /dev/dma_heap is absent; otherwise kselftest results report allocation/import, zeroing, compatibility, and expected error outcomes per heap.
