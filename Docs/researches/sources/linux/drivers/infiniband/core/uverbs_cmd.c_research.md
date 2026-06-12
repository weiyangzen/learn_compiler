# Research: sources/linux/drivers/infiniband/core/uverbs_cmd.c

## Purpose

This file implements the legacy write and write-ex command handlers for RDMA userspace verbs. It copies ABI requests from userspace, validates handles and capabilities, creates or modifies RDMA core objects through device driver operations, returns ABI responses, manages uverbs object lifetimes, and declares the write-command UAPI definition table used by the uverbs dispatcher.

## Important APIs/Data Structures

- `uverbs_response()`, `uverbs_request()`, and the `uverbs_req_iter` helpers implement extensible request/response copying, zero-fill behavior, and parsing of commands with trailing arrays.
- `ib_alloc_ucontext()` and `ib_init_ucontext()` allocate and initialize an RDMA userspace context, including cgroup charging, user capabilities, driver `alloc_ucontext`, and restrack setup.
- Object handlers cover device context/query, port query, PD, XRCD, MR, MW, completion channel, CQ, QP, AH, multicast, flow, WQ, RWQ indirection table, and SRQ commands.
- `xrcd_table_entry` and the uverbs device `xrcd_tree` map inodes to shared XRCD objects.
- Flow helpers `flow_resources_alloc()`, `flow_resources_add()`, `ib_uverbs_flow_resources_free()`, and spec conversion functions manage action/counter references and convert userspace flow specs.
- `uverbs_def_write_intf[]` declares all legacy write/write-ex objects, command numbers, handlers, ABI struct sizes, and required driver methods.

## Control Flow

- Each command handler begins by copying a fixed request or starting an iterator over a fixed header plus trailing arrays. Unsupported nonzero extension bytes are rejected through `copy_struct_from_user()` or `uverbs_request_finish()`.
- Creation commands allocate a uobject, look up prerequisite objects, allocate or call a driver/core constructor, fill kernel object back-pointers and restrack state, drop read references, finalize the uobject, and copy a handle response.
- Destruction commands read the handle, obtain the uobject for destroy, snapshot event counters when applicable, call `uobj_put_destroy()` or `uobj_perform_destroy()`, and return any destroy response.
- Context setup creates an async event fd object first, initializes the driver ucontext, stores it in the file with release ordering, initializes the event file, and commits the uobject.
- QP/CQ/SRQ/WQ/RWQ creation validates command masks, ports, QP types, raw-packet permissions, completion vectors, object dependencies, and driver method availability before calling the relevant device operation.
- Work request posting parses WQE and SGE arrays, marshals userspace send or receive WRs into kernel linked lists, posts them through `post_send`, `post_recv`, or `post_srq_recv`, reports bad WR indices, and frees all temporary WR memory.
- Flow creation validates raw capability, flow flags, port, QP type, and spec sizes, converts each userspace spec into kernel `ib_flow_attr` storage, tracks referenced action/counter resources, and installs the returned flow object.
- The bottom UAPI table binds object types to handlers and enforces method availability using `UAPI_DEF_OBJ_NEEDS_FN` and `UAPI_DEF_METHOD_NEEDS_FN`.

## Dependencies

- RDMA core object infrastructure from `rdma_core.h` supplies uobject allocation, lookup, finalize, abort, destroy, and assignment helpers.
- `uverbs.h` supplies wrapper structures, event handlers, async/completion event file helpers, flow conversion declarations, and ucontext/file definitions.
- Driver operations under `ib_device->ops` implement provider-specific allocation, destruction, query, modify, posting, memory registration, flow, and queue operations.
- Kernel APIs include `copy_struct_from_user`, `copy_to_user`, `clear_user`, fd/inode lookup, rbtrees, cgroup charging, restrack, and memory allocation.
- RDMA capability helpers gate raw packet operations, privileged QKey usage, port validity, AH type selection, and OPA LID conversion.

## Integration Points

- The uverbs dispatcher consumes `uverbs_def_write_intf[]` to route `IB_USER_VERBS_CMD_*` and `IB_USER_VERBS_EX_CMD_*` write commands to these handlers.
- Userspace verbs libraries depend on the exact response zero-fill, truncation, `response_length`, handle assignment, and event-count reporting semantics implemented here.
- RDMA provider drivers integrate through `ib_device->ops`; this file prepares core objects and `ib_udata`, while providers allocate hardware resources and may update returned capabilities.
- Event handling integrates with default async event files and completion channels created by `GET_CONTEXT` and `CREATE_COMP_CHANNEL`.
- Memory registration commands connect to provider `reg_user_mr`/`rereg_user_mr` operations, which commonly rely on `umem.c`, `umem_odp.c`, or `umem_dmabuf.c` helpers.

## Risks

- Error unwinds are high-risk because most create paths hold several object references and may have partially initialized driver objects, event-file refs, restrack entries, or use counts.
- ABI extensibility requires strict zero checking of unused bytes and careful `response_length` reporting. Relaxing or tightening those rules can break old or new userspace.
- Work request parsing uses user-controlled counts and sizes. The code includes overflow checks, but changes must preserve them to avoid allocation overflow or out-of-bounds reads.
- QP modify has state- and port-specific validation before calling the core modify operation. Incorrect validation can permit invalid transitions or reject valid SQD/RTR path updates.
- Flow spec conversion must maintain size alignment, reserved-field rejection, action/counter reference accounting, and tunnel/IPv6 field width checks.
- XRCD sharing by inode is protected by `xrcd_tree_mutex`; races in insert/delete or use count handling can leak shared XRCDs or destroy them while still referenced.

## Test/Build Signals

- Build signal: `uverbs_def_write_intf[]` must compile with all declared command structs, object IDs, and method names, and exported flow helpers must resolve.
- ABI smoke signal: `GET_CONTEXT`, `QUERY_DEVICE`, `QUERY_PORT`, `ALLOC_PD`, `CREATE_CQ`, `CREATE_QP`, `REG_MR`, `POST_SEND`, `POST_RECV`, and destroy counterparts should round-trip handles and responses.
- Extended ABI signal: write-ex commands should set `response_length` and reject unsupported comp masks or nonzero reserved fields.
- Error-path signal: invalid handles, missing driver methods, unsupported QP types, bad ports, excessive WQE/SGE counts, duplicate or malformed flow specs, and failed driver constructors should unwind without leaked uobjects or use counts.
- Event signal: destroying CQ, QP, SRQ, or WQ objects should report async/completion event counters accumulated by handlers declared in `uverbs.h`.
