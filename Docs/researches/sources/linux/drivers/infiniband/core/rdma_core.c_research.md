# Research: sources/linux/drivers/infiniband/core/rdma_core.c

## Purpose

`rdma_core.c` owns core uverbs object lifetime management. It allocates, looks up, locks, commits, aborts, destroys, and tears down userspace RDMA objects represented by `struct ib_uobject`, including both IDR/XArray-backed handles and file-descriptor-backed objects.

## Important APIs/Data Structures

- `struct ib_uobject` is the central handle object, with `ref`, `usecnt`, `context`, `object`, `id`, `list`, and `uapi_object`.
- `uverbs_idr_class` and `uverbs_fd_class` implement the `uverbs_obj_type_class` operations for XArray handles and FD handles.
- `rdma_alloc_begin_uobject()`, `rdma_alloc_commit_uobject()`, and `rdma_alloc_abort_uobject()` implement the new-object transaction.
- `rdma_lookup_get_uobject()` and `rdma_lookup_put_uobject()` implement object lookup, reference acquisition, and access-mode locking.
- `uobj_destroy()`, `__uobj_get_destroy()`, and `__uobj_perform_destroy()` support command-triggered destruction.
- `uverbs_destroy_ufile_hw()` tears down all hardware objects and the ucontext associated with an open uverbs file.

## Control Flow

Object creation starts in `rdma_alloc_begin_uobject()`, which takes `hw_destroy_rwsem`, allocates an `ib_uobject`, and reserves either an XArray slot or an FD. Handlers attach the real hardware object, then `rdma_alloc_commit_uobject()` adds the uobject to the file list, unlocks the use count, publishes the handle, and releases the semaphore. On error, `rdma_alloc_abort_uobject()` optionally destroys the hardware object and unwinds the reservation.

Lookup uses the object's type class. IDR lookup loads from `ufile->idr` under RCU and gets a kref; FD lookup uses `fget()` and validates file operations and ownership. `uverbs_try_lock_object()` then applies read, write, or destroy access semantics through `usecnt`.

Destruction funnels through `uverbs_destroy_uobject()`. It calls type-specific `destroy_hw`, clears object/context pointers, removes list entries, removes handles for explicit destroy, drops list references, and handles abort-specific kref ownership. File close or driver removal invokes `uverbs_destroy_ufile_hw()`, which serializes cleanup with a write lock and repeatedly destroys listed uobjects before deallocating the ucontext.

## Dependencies

- Kernel reference/lifetime primitives: `kref`, RCU, SRCU, rwsem, atomics, XArray, file descriptors, anon inodes.
- RDMA uverbs definitions from `<rdma/uverbs_types.h>`, `<rdma/uverbs_ioctl.h>`, and `rdma_core.h`.
- RDMA cgroup accounting via `ib_rdmacg_try_charge()` and `ib_rdmacg_uncharge()`.
- Device operations such as `dealloc_ucontext`, `disassociate_ucontext`, and optional `ufile_hw_cleanup`.

## Integration Points

This file is the bridge between uverbs command decoding and provider hardware operations. Command handlers use `uverbs_get_uobject_from_file()` and `uverbs_finalize_object()` to access or create objects. Driver-specific object types plug in through `uverbs_obj_type_class`. File-backed event and async objects integrate with Linux VFS release callbacks through `uverbs_uobject_fd_release()`.

## Risks

- Lifetime correctness depends on matching krefs across XArray slots, file references, object lists, and command lookups.
- Leaving destroyed objects visible under RCU is intentional; write-locking via `usecnt == -1` prevents concurrent access during the grace window.
- Driver `destroy_hw` failures during close can leave objects until later cleanup attempts or forced failure handling.
- Mixing FD and IDR object conventions is error-prone; FD objects are lookup-read-only and rely on file release for final put.
- `hw_destroy_rwsem` ordering is central to avoiding races between device removal, close, and active syscalls.

## Test/Build Signals

- Build signals include successful linkage of exported `uverbs_idr_class`, `uverbs_fd_class`, `uverbs_uobject_put()`, and `uverbs_uobject_fd_release()`.
- Runtime signals include clean uverbs file close without leaked uobjects, successful command create/destroy cycles, and no `WARN_ON` from use-count assertions.
- Device removal tests should verify `uverbs_destroy_ufile_hw(..., RDMA_REMOVE_DRIVER_REMOVE)` disassociates mmap/ucontext state and rejects non-destroy commands.
- FD object tests should cover allocation abort, user close, and lookup while a file reference is held.
