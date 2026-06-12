# Research: sources/linux/drivers/infiniband/core/uverbs.h

## Purpose

This header defines shared internal state and helper declarations for the RDMA userspace verbs implementation. It centralizes uverbs device/file/event lifetime structures, userspace object wrappers for QP/CQ/SRQ/WQ/XRCD/flow-related resources, common `ib_udata` setup helpers, event handler prototypes, and small ABI conversion helpers used by the uverbs command and ioctl implementations.

## Important APIs/Data Structures

- `ib_uverbs_init_udata()` and `ib_uverbs_init_udata_buf_or_null()` initialize `struct ib_udata` from userspace input/output buffers.
- `struct ib_uverbs_device` represents one uverbs character device and carries RDMA device pointer, cdev, xrcd tree, SRCU disassociation state, file list, and parsed uverbs API.
- `struct ib_uverbs_event_queue`, `struct ib_uverbs_async_event_file`, and `struct ib_uverbs_completion_event_file` model async and completion event fds.
- `struct ib_uverbs_dmabuf_file` tracks a uverbs-owned dma-buf export/import object with revocation, mmap, p2p provider, kref, and completion state.
- `struct ib_uevent_object` embeds an `ib_uobject` with async event accounting and an event-file pointer. QP, CQ, SRQ, and WQ wrappers build on it.
- `struct ib_uqp_object`, `struct ib_ucq_object`, `struct ib_usrq_object`, `struct ib_uwq_object`, and `struct ib_uxrcd_object` add resource-specific lists, counters, locks, and XRCD references.
- `struct ib_uverbs_flow_spec` mirrors userspace flow spec variants before conversion to kernel `union ib_flow_spec`.
- `make_port_cap_flags()` maps kernel port capabilities to the historical uverbs port-capability ABI.
- `ib_uverbs_get_async_event()` resolves an optional async-event uobject attribute or falls back to the file default async event file.

## Control Flow

- The header itself has no module entry point, but it encodes lifetime rules in comments: uverbs devices are held by the module and by opens; uverbs files are held by VFS and event files; event queues are held by their file descriptors and associated main objects.
- Command handlers initialize `ib_udata` with these helpers before calling driver operations that consume variable user data.
- Object creation paths allocate one of the wrapper structs, set event-file pointers and lists, then finalize the embedded `ib_uobject`.
- Event handling functions declared here append `ib_uverbs_event` objects to event queues and maintain per-object reported counters.
- Flow conversion and port attribute conversion functions are declared for use by command handlers that need to translate between UAPI structs and core RDMA structs.

## Dependencies

- RDMA headers provide core verbs types, user verbs ABI structures, uverbs standard object types, and named ioctl definitions.
- Kernel infrastructure includes krefs, IDR, mutexes, completions, cdevs, spinlocks, wait queues, async notification, and list management through included headers and declarations.
- Several declared functions are implemented in sibling uverbs core files, including command handlers, event files, ioctl dispatch, object destruction, and type-specific handlers.

## Integration Points

- `uverbs_cmd.c` consumes nearly every structure in this header for legacy write command implementations.
- Uverbs main/event/ioctl/type files use the event queue structures and handler prototypes to connect RDMA async/completion callbacks to userspace event fds.
- RDMA drivers see `struct ib_udata` prepared by these helpers and receive ucontext, CQ, QP, SRQ, AH, MR, and WQ operations that originate from uverbs.
- The dma-buf wrapper integrates uverbs object lifetime with dmabuf revocation and mmap tracking.

## Risks

- This header is a shared contract: changing wrapper layouts, event counters, or lifetime expectations can break command handlers and object-type destroy functions across multiple files.
- `ib_uverbs_get_async_event()` takes a uobject reference when it returns an event file; callers must release that reference on all error and success paths that do not transfer ownership.
- The `make_port_cap_flags()` helper preserves a historical ABI quirk around `IB_UVERBS_PCF_IP_BASED_GIDS`; simplifying it would change userspace-visible behavior.
- Event queues and object lists use mixed spinlock/mutex/refcount ownership patterns, so consumers must respect the intended locking in implementation files.

## Test/Build Signals

- Build signal: all uverbs implementation files should compile against this header without duplicate or missing prototypes.
- ABI signal: query-port responses should preserve the expected port capability mask behavior, especially `IP_BASED_GIDS`.
- Event signal: CQ, QP, SRQ, WQ, and async event paths should update the counters stored in wrapper objects and report them during destroy commands.
- Lifetime signal: opening and closing uverbs files and event fds should drop krefs and complete dmabuf or event queue teardown without leaked references.
