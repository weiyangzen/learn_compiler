# Research: sources/linux/drivers/infiniband/core/uverbs_std_types_async_fd.c

## Purpose

`uverbs_std_types_async_fd.c` implements the standard async event FD object. It lets userspace allocate a dedicated file descriptor that receives asynchronous device and object events through the event queue machinery in `uverbs_main.c`.

## Important APIs and Data Structures

The main handler is `UVERBS_METHOD_ASYNC_EVENT_ALLOC`. The object destructor is `uverbs_async_event_destroy_uobj()`, and the FD release path is `uverbs_async_event_release()`. The object is declared as `UVERBS_OBJECT_ASYNC_EVENT` with `UVERBS_TYPE_ALLOC_FD()` and uses `uverbs_async_event_fops`.

Important structures include `ib_uverbs_async_event_file`, its embedded `ib_uobject`, the associated `ib_uverbs_event_queue`, and the registered `ib_event_handler`.

## Control Flow

Allocation obtains the newly allocated FD uobject from the attribute bundle and calls `ib_uverbs_init_async_event_file()`. That initializer sets up the event queue, possibly installs the file as the owning uverbs file's default async event file, and registers the RDMA event handler.

The object destroy callback unregisters the event handler. During provider removal it also injects `IB_EVENT_DEVICE_FATAL` into the queue so userspace can observe the end of the event stream. The FD release path deliberately delays event queue cleanup until after `uverbs_uobject_fd_release()` so a fatal event produced during disassociation remains visible before the stream is closed.

## Dependencies

The file depends on `rdma/uverbs_std_types.h`, `rdma/uverbs_ioctl.h`, `rdma_core.h`, and `uverbs.h`. It calls event queue helpers from `uverbs_main.c` and uobject FD release helpers from the uobject core.

## Integration Points

Async event FDs are referenced by CQ, QP, SRQ, and WQ creation methods through optional event FD attributes. `uverbs_uapi.c` chains `uverbs_def_obj_async_fd[]` into the core uAPI. `uverbs_main.c` supplies the file operations and event enqueue/read logic.

## Risks

The main risk is losing or prematurely clearing fatal-device notification during disassociation. The explicit release ordering is designed to preserve that signal. Event handler unregister must happen before final queue teardown to avoid producer races. Reference handling around the uobject during FD release must keep the event file alive until cleanup is complete.

## Test and Build Signals

Tests should allocate async event FDs, poll and read events, close FDs with and without queued events, create objects bound to the event FD, and remove the provider while the FD is still open. Build signals include successful resolution of `uverbs_async_event_fops`, `IB_EVENT_DEVICE_FATAL`, and the async object UAPI declarations.
