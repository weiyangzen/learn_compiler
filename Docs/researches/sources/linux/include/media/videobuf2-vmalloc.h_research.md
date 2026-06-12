# Research: sources/linux/include/media/videobuf2-vmalloc.h

## Purpose
This header exposes the vmalloc-backed memory backend for videobuf2 queues. It is useful for devices or paths that need kernel-virtual contiguous memory rather than DMA-contiguous memory.

## Important APIs and Data Structures
The sole public object is `vb2_vmalloc_memops`, an exported `struct vb2_mem_ops` implementation. Drivers select it as a queue memory backend when vmalloc-backed buffers are suitable.

## Control Flow
A driver assigns `q->mem_ops = &vb2_vmalloc_memops` before initializing the vb2 queue. The vb2 core invokes the backend for allocation, mapping, vaddr lookup, and cleanup according to the selected memory model. Drivers that process buffers on the CPU commonly use `vb2_plane_vaddr()` to access the vmalloc memory.

## Dependencies
The header depends on `videobuf2-v4l2.h` and the generic vb2 memory operation contract. Its implementation is outside this header, but consumers rely on the `vb2_mem_ops` ABI from `videobuf2-core.h`.

## Integration Points
It integrates CPU-oriented V4L2/vb2 drivers, emulated devices, and non-DMA processing paths with the same userspace buffer lifecycle as DMA backends. It can also support read/write-style access through vb2 file I/O paths when the queue is configured accordingly.

## Risks
Vmalloc memory is not physically contiguous, so DMA hardware cannot generally consume it directly. Drivers must avoid choosing this backend for devices that require DMA addresses or scatter/gather tables unless another mapping layer exists.

## Test and Build Signals
Build coverage requires videobuf2 support. Runtime signals include successful buffer allocation/mmap, valid kernel virtual addresses via vb2 helpers, correct CPU-side payload handling, and expected failure or avoidance on DMA-only hardware paths.
