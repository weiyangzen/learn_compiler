# Research: sources/linux/drivers/media/common/videobuf2/videobuf2-memops.c

## Purpose
`videobuf2-memops.c` contains shared memory helper routines used by vb2 memory backends. It pins userspace virtual address ranges into frame vectors and provides common VMA open/close callbacks that keep mmapped vb2 buffers alive while userspace mappings exist.

## Important APIs/Data Structures
- `vb2_create_framevec()` maps a userspace virtual address range to a complete `struct frame_vector` of PFNs/pages.
- `vb2_destroy_framevec()` releases and destroys a frame vector created by `vb2_create_framevec()`.
- `const struct vm_operations_struct vb2_common_vm_ops` exports common `.open` and `.close` handlers for vb2 mmap VMAs.
- `struct vb2_vmarea_handler` is expected in `vma->vm_private_data`; its `refcount`, `put`, and `arg` fields are used by the common VM callbacks.

## Control Flow
- `vb2_create_framevec()` computes the first and last pages covering `start` and `length`, allocates a frame vector, calls `get_vaddr_frames()`, and accepts only a complete mapping. On partial or failed mapping it releases acquired frames and destroys the vector.
- `vb2_destroy_framevec()` calls `put_vaddr_frames()` and `frame_vector_destroy()` to release page/PFN references.
- `vb2_common_vm_open()` increments the backing buffer refcount when a VMA is opened or duplicated.
- `vb2_common_vm_close()` calls the backend-provided `put` callback when a VMA is closed, allowing the allocator to free storage only after all mappings disappear.

## Dependencies
- Uses Linux slab, module, DMA mapping, vmalloc, mm, scheduler, and file headers.
- Depends on `<media/videobuf2-v4l2.h>` and `<media/videobuf2-memops.h>`.
- Relies on frame-vector helpers such as `frame_vector_create`, `get_vaddr_frames`, `put_vaddr_frames`, and `frame_vector_destroy`.

## Integration Points
- `videobuf2-dma-contig.c`, `videobuf2-dma-sg.c`, and `videobuf2-vmalloc.c` use `vb2_create_framevec()` and `vb2_destroy_framevec()` for USERPTR import.
- The same memory backends set `vma->vm_ops = &vb2_common_vm_ops` after successful mmap and provide a `vb2_vmarea_handler` in `vm_private_data`.
- `videobuf2-core.c` indirectly depends on this file whenever memory backends process USERPTR or MMAP buffers.

## Risks
- USERPTR import requires a complete frame-vector mapping; partial mappings are rejected with `-EFAULT`, and callers must handle that as userspace input failure.
- The `write` argument controls pin direction; passing the wrong value can break dirty tracking or copy-back semantics for capture buffers.
- `vb2_common_vm_ops` assumes `vma->vm_private_data` points to a valid `vb2_vmarea_handler`; misuse by a backend can crash on mmap open/close.
- Buffer lifetime depends on balanced VMA open/close refcounting. Any backend that bypasses these ops can free memory still mapped by userspace.

## Test/Build Signals
- Build signals are exported `vb2_create_framevec`, `vb2_destroy_framevec`, and `vb2_common_vm_ops` resolving for all vb2 memory backends.
- Runtime tests should cover USERPTR ranges spanning one page, multiple pages, partial invalid mappings, writable capture mappings, mmap duplication/fork, and VMA close releasing the final backend reference.
- Debug output from `vb2_common_vm_open`/`close` can help confirm mmap refcount balance.
