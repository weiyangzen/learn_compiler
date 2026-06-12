# Research: sources/linux/drivers/accel/habanalabs/common/memory_mgr.c

## Purpose
This file implements a small generic mmap-capable buffer manager used by the Habanalabs driver for per-open memory objects such as command buffers or timestamp buffers. It provides handle allocation through an idr, reference counting, single-mmap enforcement, VMA close handling, and manager init/fini helpers.

## Important APIs and data structures
The central object is `struct hl_mmap_mem_buf`, which is not defined here but is manipulated as a refcounted handle with a behavior vtable (`struct hl_mmap_mem_buf_behavior`), a `handle`, mmap state, and manager backpointer.

`hl_mmap_mem_buf_alloc` allocates a new buffer object, inserts it into the manager idr, constructs the externally visible handle from the idr slot plus `behavior->mem_id`, initializes the refcount, and delegates actual backing allocation to `behavior->alloc`.

`hl_mmap_mem_buf_get`, `hl_mmap_mem_buf_put`, and `hl_mmap_mem_buf_put_handle` implement reference acquisition/release by pointer or handle.

`hl_mem_mgr_mmap` is the VMA entry point that resolves `vma->vm_pgoff` into a buffer handle, validates mapping size and user accessibility, enforces one active mmap through `atomic_cmpxchg`, installs VMA ops, and delegates actual mapping to `behavior->mmap`.

`hl_mem_mgr_init`, `hl_mem_mgr_fini`, and `hl_mem_mgr_idr_destroy` manage the parent `struct hl_mem_mgr`.

## Control flow
Allocation begins in `hl_mmap_mem_buf_alloc`: allocate the descriptor, allocate an idr slot while holding `mmg->lock`, derive the final handle by combining the slot id with `behavior->mem_id`, call the behavior-specific allocator, and return the populated buffer descriptor.

User mmap enters `hl_mem_mgr_mmap`. It interprets the VMA page offset as a handle, clears `vm_pgoff` so the later low-level mmap sees zero offset, takes a reference with `hl_mmap_mem_buf_get`, validates the requested VMA size against `ALIGN(buf->mappable_size, PAGE_SIZE)`, checks `access_ok`, enforces "not already mapped", stores the buffer in `vm_private_data`, and calls the behavior’s `mmap` hook. On success it records `real_mapped_size` and restores the encoded handle in `vm_pgoff`.

VMA close enters `hl_mmap_mem_buf_vm_close`. It subtracts the closed subrange from `real_mapped_size`; only when the remaining mapped size reaches zero does it clear the mmap flag, drop the buffer reference, and clear `vm_private_data`.

Manager teardown in `hl_mem_mgr_fini` iterates all remaining idr entries, calls `hl_mmap_mem_buf_put` on each, and optionally records stats for buffers that could not be destroyed because other references still exist. `hl_mem_mgr_idr_destroy` is a final assertion-like destroy step expected to run only after the idr is empty.

## Dependencies
This file depends on core Habanalabs buffer and manager definitions in `habanalabs.h`, kernel idr/kref/vma primitives, and behavior-specific callbacks supplied by callers.

The implementation is generic and does not know the concrete buffer type; ownership of real backing memory is delegated through `behavior->alloc`, `behavior->mmap`, and `behavior->release`.

## Integration points
The main integration point in the provided subset is `memory.c`, which uses this manager for timestamp buffers through `hl_ts_behavior`. The file comments also mention command buffers as tracked object types.

Open-file lifecycle code in `habanalabs_drv.c` initializes one `hl_mem_mgr` per `hl_fpriv`, and per-file teardown is expected to call `hl_mem_mgr_fini` plus `hl_mem_mgr_idr_destroy`.

## Risks
The file relies on careful handle encoding/decoding: idr index and `mem_id` are packed into a page-shifted handle. Any mismatch with callers’ handle interpretation would break lookup or type identification.

`hl_mem_mgr_mmap` only allows one active mmap per buffer, enforced with an atomic flag. Callers expecting multiple concurrent mappings of the same handle will fail with `-EINVAL`.

Teardown behavior is intentionally tolerant of leaked references, but that means callers must inspect `hl_mem_mgr_fini_stats` or logs to detect objects that outlived their file/context lifetime.

## Test and build signals
Build signals are straightforward: the file is a helper layer, so type consistency of `hl_mmap_mem_buf`, behavior callbacks, and manager teardown stats is the main requirement.

Runtime signals include debug/error messages for missing handles, wrong mmap sizes, invalid user pointers, repeated mappings, and non-empty manager destruction.

Validation should cover handle lookup, mmap/close reference transfer, repeated mmap rejection, `put_handle` behavior, and manager teardown with and without leaked references.
