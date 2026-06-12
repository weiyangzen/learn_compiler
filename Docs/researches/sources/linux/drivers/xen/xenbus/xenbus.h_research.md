# Research: sources/linux/drivers/xen/xenbus/xenbus.h

## Purpose
`xenbus.h` is the private header for Xenbus implementation files. It defines internal bus, request, watch-event, and Xenstore initialization structures and declares cross-file functions and shared globals for Xenstore communication, device probing, suspend/resume, ring mapping, and user-device reply routing.

## Important APIs and Data Structures
- `struct xen_bus_type` wraps a Linux `bus_type` with Xenstore root path, path depth, bus-id/probe callbacks, and otherend watch handlers.
- `enum xenstore_init` identifies PV, HVM, local, unknown Xenstore setup paths.
- `struct xs_watch_event` represents queued Xenstore watch events.
- `struct xb_req_data` tracks a Xenstore request through queued, waiting, replied, or aborted states, including message header, body, kref, vectors, callback, and user request context.
- Shared globals include `xen_store_domain_type`, `xs_reply_list`, `xb_write_list`, `xb_waitq`, `xb_write_mutex`, `xs_response_mutex`, `xenbus_dev_groups`, and `xb_dev_generation_id`.

## Control Flow
The header coordinates internal flow but does not implement it. Xenbus probe initializes Xenstore and calls `xs_init()`/`xb_init_comms()`. Xenstore requests are queued as `xb_req_data`, written by `xenbus_comms.c`, completed through callbacks, and optionally sent to userspace by `xenbus_dev_frontend.c`. Bus-specific probe files call `xenbus_probe_devices()` and `xenbus_dev_changed()`, while generic device lifecycle flows through `xenbus_dev_probe()` and `xenbus_dev_remove()`.

## Dependencies
It depends on Linux mutex and `uio` definitions, Xenbus public headers, Linux list/kref/waitqueue types through included users, and Xenstore message definitions from Xen headers.

## Integration Points
Every listed Xenbus implementation file includes this header. It connects core probe, frontend/backend probe variants, low-level comms, client ring helpers, backend/frontend miscdevices, and Xenstore request code outside the listed set.

## Risks
The private structures encode concurrency contracts across files: `xb_write_mutex` protects write/reply lists, `xs_response_mutex` blocks save/restore during partial reads, and request state transitions require memory barriers in implementation files. Misuse of these internals can corrupt Xenstore request ordering or lose user-visible replies.

## Test and Build Signals
Compile signals include consistency between declarations and definitions in the Xenbus objects. Runtime signals include no unresolved exported symbols, functioning Xenstore request/reply dispatch, correct bus device attributes from `xenbus_dev_groups`, and stable request lifecycle across suspend/resume and userspace `/dev/xen/xenbus` interactions.
