# Research: sources/linux/include/rdma/uverbs_types.h

## Purpose
`uverbs_types.h` defines the core lifetime model for RDMA userspace objects, including object type classes, IDR/FD-backed object specializations, the per-open uverbs file context, and core allocation/lookup/destroy APIs.

## Important APIs/Data Structures
`enum rdma_lookup_mode` defines read, write, and destroy lookup modes. `struct uverbs_obj_type_class` provides function pointers for allocation begin/commit/abort, lookup get/put, hardware destruction, handle removal, and object swapping. `struct uverbs_obj_type` pairs a class with an object size.

`struct uverbs_obj_idr_type` specializes IDR objects with a `destroy_object()` callback. `struct uverbs_obj_fd_type` specializes FD-backed objects with file operations, name, flags, and a destroy callback. `struct ib_uverbs_file` stores per-file context, ucontext locking, async event file, uobject lists, destroy rwsem, xarray IDR, mmap state, and disassociation lock.

Core APIs include `rdma_lookup_get_uobject()`, `rdma_lookup_put_uobject()`, `rdma_alloc_begin_uobject()`, `rdma_alloc_abort_uobject()`, `rdma_alloc_commit_uobject()`, `rdma_assign_uobject()`, `uverbs_uobject_get()`, `uverbs_uobject_put()`, `uverbs_try_lock_object()`, `uverbs_uobject_fd_release()`, and `uverbs_uobject_release()`.

## Control Flow
The documented object lifetime flows are allocation begin then commit or abort, lookup get then put for access, and destroy lookup followed by remove/hardware destroy/put. The class callbacks implement those phases for IDR or FD objects. Per-file synchronization uses `hw_destroy_rwsem`, `uobjects_lock`, `ucontext_lock`, and file krefs to prevent driver calls during teardown or disassociation.

## Dependencies
The header depends on Linux kernel primitives and `rdma/ib_verbs.h` for IB object definitions and remove reasons. It is the base dependency for higher-level uverbs ioctl and standard type helpers.

## Integration Points
RDMA uverbs object definitions choose IDR or FD allocation macros from this file. The ioctl parser and standard type wrappers delegate lookup, allocation, and destruction to these class operations. Driver methods interact with `ib_uverbs_file` through parsed attribute bundles and object type classes.

## Risks
The lifetime rules are strict: consuming or not consuming krefs differs by callback, destroy mode is not the same as write mode, and disassociation must prevent later driver callbacks. Incorrect object size macros can under-allocate objects, but the macros include build-time checks against `sizeof(struct ib_uobject)`.

## Test/Build Signals
Build signals include object allocation macro checks and all object classes implementing required callbacks. Runtime signals include uobject refcount correctness, fd release paths, IDR lookup behavior, context cleanup under device removal, and lockdep coverage for destroy/read/write synchronization.
