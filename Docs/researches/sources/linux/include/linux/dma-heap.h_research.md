# Research: sources/linux/include/linux/dma-heap.h

## Purpose
This header declares the DMA heap framework, which exposes named allocators for DMA-BUF backed memory.

## Important APIs/Data Structures
`struct dma_heap_ops` provides an `allocate()` callback returning a `struct dma_buf` for a heap, length, file flags, heap flags, and caller task. `struct dma_heap_export_info` names a heap, supplies ops, private data, and optional expected-device metadata. `dma_heap_add()` registers a heap and `dma_heap_get_drvdata()` retrieves heap-private state.

## Control Flow
A heap provider fills export info and calls `dma_heap_add()`. Userspace or kernel allocation paths select a heap by name and invoke its `allocate()` op, which returns a dma-buf.

## Dependencies
It depends on dma-buf, device structures, task structures, and optional memory accounting through the exported `mem_accounting` flag.

## Integration Points
DMA heaps are allocation sources for graphics, media, camera, and accelerator stacks that exchange memory through dma-buf file descriptors.

## Risks
Heap providers must enforce allocation flags, accounting, alignment, and security constraints. Expected-device metadata must not be treated as proof that only one device can access the buffer.

## Test/Build Signals
Signals include heap registration, allocation success/failure, dma-buf export lifetime, heap-private data lookup, and userspace allocation ABI tests.
