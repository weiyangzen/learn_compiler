# Research: sources/linux/include/media/videobuf2-memops.h

## Purpose
This header exposes common memory-management helpers used by videobuf2 allocator backends. It centralizes VMA open/close reference tracking and frame-vector helpers for pinning or describing userspace memory.

## Important APIs and Data Structures
`struct vb2_vmarea_handler` carries a reference counter, a `put` callback, and callback argument for shared VMA lifetime handling. `vb2_common_vm_ops` is the common `vm_operations_struct` used by vb2 mmap implementations. `vb2_create_framevec()` creates a `struct frame_vector` for a userspace address range and access direction; `vb2_destroy_framevec()` releases it.

## Control Flow
Allocator implementations attach a `vb2_vmarea_handler` to a VMA and use `vb2_common_vm_ops` so VMA open/close can retain and release buffer references. USERPTR-capable backends call `vb2_create_framevec()` to acquire a frame-vector description of user memory and later call `vb2_destroy_framevec()` during cleanup.

## Dependencies
The header depends on `videobuf2-v4l2.h`, Linux mm definitions, refcounting, and media frame-vector support. It is a support header for allocator implementations rather than a queue-facing API.

## Integration Points
It is used by vb2 memory backends such as vmalloc, DMA contiguous, and DMA scatter/gather implementations. Its VMA operations connect `mmap()` lifetimes to vb2 buffer reference counts.

## Risks
Wrong refcount/callback pairing can leak buffers or free memory still mapped into userspace. Frame-vector creation depends on correct start, length, and write-direction arguments; mismatches can break USERPTR DMA/cache semantics. The API assumes callers follow mm lifetime rules.

## Test and Build Signals
Build coverage requires videobuf2, mm, and frame-vector support. Runtime signals include balanced VMA open/close reference counts, successful USERPTR frame-vector creation and destruction, clean unmap behavior while buffers are still queued or exported, and absence of use-after-free under mmap stress.
