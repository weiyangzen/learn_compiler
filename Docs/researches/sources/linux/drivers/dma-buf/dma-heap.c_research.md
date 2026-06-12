# Research: sources/linux/drivers/dma-buf/dma-heap.c

## Purpose
Implements the generic userspace DMA-BUF heap framework. It registers `/dev/dma_heap/*` character devices, dispatches allocation ioctls to heap-specific backends, manages heap minors, and exposes helper accessors for heap drivers.

## Important APIs/data structures
- `struct dma_heap`: stores heap name, ops, private data, device number, list node, and cdev.
- Exported helpers:
  - `dma_heap_get_drvdata()`
  - `dma_heap_get_name()`
  - `dma_heap_add()`
- Internal file operations:
  - `dma_heap_open()`
  - `dma_heap_ioctl()`
  - `dma_heap_ioctl_allocate()`
- Global state:
  - `heap_list`
  - `heap_list_lock`
  - `dma_heap_minors`
  - `dma_heap_class`

## Control flow
Subsystem init allocates a character-device range and creates the `dma_heap` class with a custom `devnode()` callback to place devices under `dma_heap/<name>`.

Heap drivers register themselves through `dma_heap_add()`: validate name and ops, allocate a heap object, reserve an unused minor from the xarray, create the cdev, create the device node, verify name uniqueness against the heap list, and then publish the heap globally.

Userspace opens a heap device, which resolves the minor back to the heap object and stores it in `file->private_data`. The single supported ioctl path validates flags and calls the heap backend's `allocate()` op, then converts the returned `struct dma_buf *` into a file descriptor via `dma_buf_fd()`.

## Dependencies
- Public DMA-BUF core and heap headers.
- Character-device, class/device, xarray, uaccess, and ioctl infrastructure.
- Heap-specific exporters that provide `struct dma_heap_ops.allocate`.

## Integration points
- Central registration point for `system_heap.c` and `cma_heap.c`.
- Bridges userspace ioctl allocation requests to backend-specific DMA-BUF exporters.
- Optional module parameter `mem_accounting` influences backend allocation behavior when consulted by heap implementations.

## Risks
- Name uniqueness is checked after device creation, so duplicate-name failures unwind several published objects.
- Only one ioctl exists; ABI extension requires careful command table management.
- No removal API appears in this file, so heap registration is effectively one-way for built-in/module-init style backends.

## Test/build signals
- Build signal: only compiled when `CONFIG_DMABUF_HEAPS` is enabled.
- Runtime signal: successful init should create the `dma_heap` class and heap device nodes under `/dev/dma_heap/`.
- Functional signal: backend allocation success returns a DMA-BUF fd to userspace through `DMA_HEAP_IOCTL_ALLOC`.
