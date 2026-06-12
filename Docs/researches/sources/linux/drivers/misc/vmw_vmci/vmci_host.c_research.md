# Research: sources/linux/drivers/misc/vmw_vmci/vmci_host.c

## Purpose
`vmci_host.c` implements the VMCI host personality and `/dev/vmci` miscdevice. It provides userspace VMX-facing ioctls for context creation, datagram send/receive, queue-pair allocation/mapping/detach, context notification checkpointing, notify-page setup, doorbell resource notification, and pending notification receipt.

## Important APIs/Data Structures
- `struct vmci_host_dev` is per-open file state with context pointer, user VMCI version, object type, and mutex.
- `struct vmci_init_blk`, `struct vmci_qp_alloc_info_vmvm`, and `struct vmci_set_notify_info` are ioctl-facing payloads.
- `host_context` is the special host VMCI context.
- `vmci_host_code_active()` and `vmci_host_users()` report host personality availability and active users.
- File operations implement open, close, poll, unlocked ioctl, and compat ioctl.
- `vmci_host_init()` registers `/dev/vmci`; `vmci_host_exit()` deregisters and tears down host context and queue-pair broker.

## Control Flow
Open allocates per-file state. `IOCTL_VMCI_VERSION*` negotiates the VMCI version and records userspace version for later compatibility decisions. `IOCTL_VMCI_INIT_CONTEXT` creates a context, copies the resulting CID back to userspace, marks the file as a context owner, increments active users, and calls the host VSOCK callback. Close destroys the context if present and decrements active users.

Datagram send copies a user datagram into kernel memory, validates length and `VMCI_DG_SIZE()`, dispatches it with the file context CID and `from_guest=true`, then copies the VMCI result back. Receive dequeues a pending datagram from the context and copies it to the supplied user buffer when successful.

Queue-pair ioctls branch on user version to support old VM-to-VM/page-file ABI and newer page-store/VA mapping ABI. Allocation calls `vmci_qp_broker_alloc()`, set-VA maps or unmaps guest memory, set-pagefile supports old host queue-pair users, and detach calls `vmci_qp_broker_detach()`.

Notification-related ioctls add/remove context-removal subscriptions, get/set checkpoint state, map/unmap the notify flag page with `get_user_pages_fast()`/`kmap()`, create/destroy/notify doorbell resources, and copy pending notification handle arrays to userspace with rollback if copy fails.

## Dependencies
This file depends on VMCI public defs/API, Linux miscdevice/file/poll/user-copy/highmem/cred/mutex/PID primitives, and local handle-array, queue-pair, datagram, doorbell, resource, context, driver, and event modules.

## Integration Points
- Userspace VMX/processes interact through `/dev/vmci` ioctls and poll.
- `vmci_context.c` provides context lifetime, datagram queues, notify flags, checkpoint state, and doorbell pending arrays.
- `vmci_queue_pair.c` provides broker allocation, map/unmap, set-page-store, and detach.
- `vmci_datagram.c` routes outgoing datagrams.
- `vmci_driver.c` calls host init/exit and uses host active/user counts for personality state.

## Risks
- This file is the main userspace trust boundary; every ioctl must validate sizes, pointers, versions, object type, and copy failures.
- Notify-page setup pins and maps a user page; close/unset must always call `vmci_ctx_unset_notify()` to avoid pinned-page leaks.
- Some old queue-pair compatibility paths intentionally pre-write success or map legacy structures; changing order can break old VMX behavior.
- `vmci_host_poll()` reads context state without taking the per-file mutex but only after object type check; context lifetime must remain tied to file close.
- Notification receive temporarily swaps pending arrays; copy-to-user failure must requeue notifications to avoid loss.

## Test/Build Signals
- Build should cover miscdevice and ioctl constants from VMCI public headers.
- Runtime tests should cover open/close, version negotiation, init-context, poll wakeups, datagram send/receive, all queue-pair ioctl variants by VMCI version, notify-page setup/unset, checkpoint get/set, doorbell notification, and failed user-copy rollback.
