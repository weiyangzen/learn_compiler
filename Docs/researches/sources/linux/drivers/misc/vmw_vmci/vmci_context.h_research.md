# Research: sources/linux/drivers/misc/vmw_vmci/vmci_context.h

## Purpose
`vmci_context.h` declares the core VMCI context structure and internal context APIs used across the VMCI host, datagram, doorbell, queue-pair, route, and resource layers. It defines the shared data model for a context ID, its pending work, privilege state, notification lists, and owned handles.

## Important APIs/Data Structures
- `struct vmci_ctx` stores global-list membership, CID, `kref`, per-context datagram queue, queue-size accounting, user version, spinlock, queue-pair/doorbell/pending-doorbell arrays, notifier list, host waitqueue, privilege flags, credentials, and notify-page state.
- `struct vmci_host` wraps the waitqueue used by host poll/receive paths.
- `struct vmci_handle_list` represents notifier-list entries.
- `struct vmci_ctx_info`, `struct vmci_ctx_chkpt_buf_info`, and `struct vmci_ctx_notify_recv_info` are ioctl-facing structures for notification management, checkpoint state, and pending notification receipt.
- `vmci_deny_interaction()` is an inline privilege-policy helper for restricted/trusted interaction decisions.
- Function declarations cover context lifetime, datagram queueing, notifications, checkpointing, doorbells, queue pairs, notify-page handling, and CID lookup.

## Control Flow
The header itself has no executable control flow beyond `vmci_deny_interaction()` and `vmci_ctx_get_id()`. The important contract is that callers use opaque `struct vmci_ctx *` references obtained from `vmci_ctx_create()` or `vmci_ctx_get()`, release them with `vmci_ctx_put()` or destruction, and use module-specific APIs to mutate owned queue-pair, doorbell, datagram, or notification state.

## Dependencies
It includes VMCI definitions, Linux atomic/kref/types/waitqueue support, and local `vmci_handle_array.h` and `vmci_datagram.h`. Because it includes `vmci_datagram.h`, the relationship between context and datagram declarations is tightly coupled.

## Integration Points
- `vmci_host.c` uses the ioctl helper structs and context APIs for `/dev/vmci` state.
- `vmci_datagram.c` depends on context queuing and privilege helpers.
- `vmci_doorbell.c` and `vmci_queue_pair.c` integrate through handle-array tracking APIs.
- `vmci_route.c` and external clients use context existence/privilege information to make routing/access decisions.

## Risks
- `struct vmci_ctx` fields are shared across modules; changes to locking assumptions or field ownership can create subtle races.
- The inline privilege helper is used as central access policy; policy changes affect datagrams and doorbells together.
- The checkpoint and notification ioctl structs are ABI-facing; layout changes can break userspace or saved-state compatibility.
- `notify` is a raw bool pointer into a mapped user page or dummy storage, so users must respect `vmci_ctx_unset_notify()` lifetime rules.

## Test/Build Signals
- Header changes should trigger a full VMCI module build because many VMCI files include it directly or indirectly.
- ABI-sensitive changes should be checked against ioctl structure sizes and user-version compatibility.
- Runtime tests should cover context creation, notify setup/unset, datagram receive, pending notification receive, and queue-pair/doorbell cleanup.
