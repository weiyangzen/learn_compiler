# Research: sources/linux/include/rdma/uverbs_std_types.h

## Purpose
`uverbs_std_types.h` provides convenience wrappers for standard uverbs object lookup, allocation, destruction, and flow-resource ownership used by write-based and ioctl-based RDMA userspace methods.

## Important APIs/Data Structures
Object helpers include `uobj_get_read()`, `ufd_get_read()`, `uobj_get_obj_read()`, `uobj_get_write()`, `uobj_get_destroy()`, `uobj_perform_destroy()`, `uobj_put_read()`, `uobj_put_write()`, `uobj_put_destroy()`, `uobj_alloc()`, `uobj_alloc_abort()`, and `uobj_finalize_uobj_create()`. `_uobj_check_id()` enforces that write-based object handles are `u32`.

Flow-related structures are `struct ib_uflow_resources` and `struct ib_uflow_object`. Flow helper APIs include `flow_resources_alloc()`, `flow_resources_add()`, `ib_uverbs_flow_resources_free()`, `ib_set_flow()`, and `uverbs_flow_action_fill_action()`. `struct uverbs_api_object` records object type attributes, class, disabled state, and object ID.

## Control Flow
Handlers use lookup macros to acquire uobjects in read, write, or destroy mode and release them with the matching put helper. Creation begins with `uobj_alloc()`, driver initialization stores the real object, and `uobj_finalize_uobj_create()` tells core code to commit or abort according to handler return status. Flow helpers attach counters/actions and QP references to flow uobjects.

## Dependencies
The header depends on `uverbs_types.h`, `uverbs_ioctl.h`, and IB user ioctl verb definitions. It relies on the lower-level uobject class operations declared in `uverbs_types.h` and RDMA/IB core objects such as QPs, counters, flow actions, and flows.

## Integration Points
This is the common helper layer for standard RDMA uverbs object implementations. It integrates object IDs with the per-file UAPI tree, bridges uobjects to driver objects, and centralizes flow-resource cleanup for methods that build packet steering flows.

## Risks
Mode mismatches are the main danger: a read lookup must be released as read, a write lookup as write, and destroy paths have distinct locking semantics. Creation code must abort or finalize every allocated uobject. Flow helpers increment QP use counts, so cleanup must release all attached resources.

## Test/Build Signals
Build signals include type checks for u32 IDs and successful linkage to core uobject operations. Runtime signals include correct uobject lock/ref behavior, create error unwinding, destroy method behavior, flow resource cleanup, and tests that invalid object IDs or wrong object types are rejected.
