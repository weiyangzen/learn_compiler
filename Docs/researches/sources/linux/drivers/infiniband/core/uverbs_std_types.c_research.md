# Research: sources/linux/drivers/infiniband/core/uverbs_std_types.c

## Purpose

`uverbs_std_types.c` defines common standard uverbs object types and destroy behavior for objects that do not have larger per-object method files. It covers PD, completion event channels, AH, MW, flow, RWQ indirection table, and XRCD objects, plus shared event queue cleanup and the default destroy handler.

## Important APIs and Data Structures

Important destructors are `uverbs_free_ah()`, `uverbs_free_flow()`, `uverbs_free_mw()`, `uverbs_free_rwq_ind_tbl()`, `uverbs_free_xrcd()`, and `uverbs_free_pd()`. Event helpers are `ib_uverbs_free_event_queue()` and `uverbs_completion_event_file_destroy_uobj()`. `uverbs_destroy_def_handler()` is exported as the no-op handler used by standard destroy methods after the framework has already performed the object destruction.

The object declarations use `DECLARE_UVERBS_NAMED_OBJECT()` and `DECLARE_UVERBS_NAMED_METHOD_DESTROY()` to bind object ids, allocation type classes, destructors, and destroy methods. `uverbs_def_obj_intf[]` chains these object trees into the core uAPI and attaches provider-op requirements through `UAPI_DEF_OBJ_NEEDS_FN()`.

## Control Flow

Each destructor first enforces object-specific lifetime rules and then calls the appropriate RDMA core or provider destroy operation. PD and RWQ indirection table destruction reject live use counts. Flow destruction calls the provider, decrements the QP use count, and frees flow resources. XRCD destruction checks a user reference count and serializes through the device XRCD tree mutex. Event queue cleanup marks the queue closed, wakes readers and async listeners, then drains all queued events.

The declarations at the bottom create destroy methods for MW, AH, flow, RWQ indirection table, XRCD, and PD. Completion channels are allocated as FD-backed uobjects with `uverbs_event_fops`; their queue is released when the FD uobject is destroyed.

## Dependencies

The file depends on `rdma/uverbs_std_types.h`, `rdma/ib_user_verbs.h`, `rdma/ib_verbs.h`, `rdma/restrack.h`, `linux/file.h`, `rdma_core.h`, and `uverbs.h`. It calls RDMA core helpers such as `rdma_destroy_ah_user()`, `ib_dealloc_pd_user()`, `ib_uverbs_dealloc_xrcd()`, and provider ops for flow and indirection-table destruction.

## Integration Points

These object definitions are imported by `uverbs_uapi.c` through `uverbs_def_obj_intf[]`. Their destructors are called by the uobject core during explicit destroy, close, or driver removal. Completion event channels integrate with CQ creation through FD attributes and with `uverbs_main.c` event file operations.

## Risks

The critical risks are use-count correctness and event queue lifetime. Destroying a PD, RWQ indirection table, flow, or XRCD while dependent objects remain would corrupt provider state, so use-count checks and mutex serialization are essential. Event queue closure must prevent new entries and release queued entries without racing readers or async notification.

## Test and Build Signals

Build coverage should ensure all declared object and method ids match UAPI headers. Runtime tests should create and destroy each object, attempt busy destroys, close FDs with pending events, remove the provider while objects exist, and verify unsupported provider callbacks remove the matching object API from the uAPI tree.
