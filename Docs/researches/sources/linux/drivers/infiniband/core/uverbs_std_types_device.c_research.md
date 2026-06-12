# Research: sources/linux/drivers/infiniband/core/uverbs_std_types_device.c

## Purpose

`uverbs_std_types_device.c` defines global methods on `UVERBS_OBJECT_DEVICE`. These methods expose context creation/query, legacy write-command invocation through ioctl marshalling, object handle introspection, port queries, port speed queries, and GID table or single GID entry queries.

## Important APIs and Data Structures

Handlers include `UVERBS_METHOD_INVOKE_WRITE`, `UVERBS_METHOD_INFO_HANDLES`, `UVERBS_METHOD_QUERY_PORT`, `UVERBS_METHOD_QUERY_PORT_SPEED`, `UVERBS_METHOD_GET_CONTEXT`, `UVERBS_METHOD_QUERY_CONTEXT`, `UVERBS_METHOD_QUERY_GID_TABLE`, and `UVERBS_METHOD_QUERY_GID_ENTRY`. `copy_port_attr_to_resp()` is exported inside the core and normalizes `ib_port_attr` into `ib_uverbs_query_port_resp`.

Important data structures include `uverbs_api_write_method`, `ib_ucontext`, `ib_port_attr`, `ib_uverbs_query_port_resp_ex`, `ib_uverbs_gid_entry`, and `ib_gid_attr`.

## Control Flow

`INVOKE_WRITE` reads a legacy write command id, finds its write method in the per-device API, fills core `ib_udata` from ioctl attributes, checks core input and output sizes, invokes the legacy handler, and finalizes any newly created uobject.

`INFO_HANDLES` validates the output buffer size, resolves a requested object id to a uAPI object, gathers matching uobject ids from the file's uobject list under spinlock, and copies the handles plus total count to userspace.

`GET_CONTEXT` reports completion vectors and core-support bits, allocates a ucontext, and initializes it. `QUERY_CONTEXT` requires an existing ucontext, reports common fields, and calls provider `query_ucontext`.

Port and GID methods obtain an existing ucontext, validate ports and flags, call RDMA core/provider query helpers, normalize output structures, and use `uverbs_copy_to()` or `uverbs_copy_to_struct_or_zero()` for ABI-safe output.

## Dependencies

The file depends on overflow helpers, `rdma/uverbs_std_types.h`, `rdma/uverbs_ioctl.h`, `rdma/opa_addr.h`, `rdma/ib_cache.h`, `rdma_core.h`, and `uverbs.h`. It calls `ib_alloc_ucontext()`, `ib_init_ucontext()`, `ib_query_port()`, `rdma_query_gid_table()`, `rdma_get_gid_attr()`, and provider callbacks such as `query_ucontext` and `query_port_speed`.

## Integration Points

Device methods are global uverbs methods chained into the core API. `GET_CONTEXT` establishes the ucontext required by most object creation methods. `INVOKE_WRITE` bridges the old write ABI into the ioctl attribute framework. GID and port query methods expose RDMA core cache state to userspace.

## Risks

Context creation must not leave a partially initialized context attached on failure. Handle enumeration must avoid sleeping while holding `uobjects_lock`, which is why it first gathers IDs into bundle memory. GID entry output uses RCU for netdev access and must always release the GID attribute. Port-speed and query methods must return `-EOPNOTSUPP` cleanly when provider callbacks are absent.

## Test and Build Signals

Tests should cover context allocation and repeated context queries, invocation of legacy write handlers through ioctl, object handle enumeration with small and exact buffers, invalid ports, OPA LID conversion in port responses, GID table entry-size compatibility, and provider callbacks missing. Build signals include correct global method declaration and header field offsets for structured output.
