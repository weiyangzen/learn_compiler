# Research: sources/linux/drivers/misc/vmw_vmci/vmci_context.c

## Purpose
`vmci_context.c` implements the host-side VMCI context registry and per-context state used by datagram delivery, doorbell notification delivery, queue-pair ownership tracking, checkpoint restore, and user notify flags. A VMCI context is the unit addressed by a context ID (CID); contexts are created by `/dev/vmci` users and by the host personality, then destroyed when their file/device owner exits.

## Important APIs/Data Structures
- `vmci_ctx_create()` allocates a `struct vmci_ctx`, initializes datagram queues, handle arrays, notifier lists, credentials, and inserts it into the global RCU-protected `ctx_list`.
- `vmci_ctx_destroy()`, `vmci_ctx_get()`, and `vmci_ctx_put()` implement lifetime management using `kref` plus RCU removal from the global context list.
- `vmci_ctx_enqueue_datagram()` and `vmci_ctx_dequeue_datagram()` manage the per-context datagram queue and notify/waitqueue signaling.
- `vmci_ctx_add_notification()` and `vmci_ctx_remove_notification()` maintain subscriptions to remote context-removal events.
- `vmci_ctx_dbell_create()`, `vmci_ctx_dbell_destroy()`, `vmci_ctx_notify_dbell()`, and notification receive/release functions track doorbells owned by, and pending for, a context.
- `vmci_ctx_qp_create()`, `vmci_ctx_qp_destroy()`, and `vmci_ctx_qp_exists()` track queue-pair handles associated with a context.
- `ctx_list` is the global list protected by `ctx_list.lock`; each context has its own `context->lock` for queues and arrays.

## Control Flow
Creation validates CID, privilege flags, and user version, allocates the context and three `vmci_handle_arr` instances, sets a dummy notify pointer, then inserts the context under `ctx_list.lock`. If the requested CID collides, it is advanced past reserved IDs until an unused CID is found.

Datagram enqueue looks up the destination context by CID, allocates a queue entry, enforces per-context queue byte limits, appends the datagram, sets the notify flag, wakes the host waitqueue, and drops the context reference. Dequeue checks pending count, optionally reports the required buffer size, removes the head entry, updates queue accounting, and clears the notify flag only when no datagrams or pending doorbells remain.

Context teardown removes the context from the global list, waits for RCU readers, then the final `kref` release fires context-removal notifications, detaches all tracked queue pairs through `vmci_qp_broker_detach()`, frees queued datagrams, frees notifier list entries, destroys handle arrays, unmaps the notify page, drops credentials, and frees the context.

Doorbell notification flow validates source/destination policy, fetches endpoint privilege flags, rejects unsupported VM-to-VM notification, and either invokes host doorbell delivery or appends a pending doorbell handle to the destination context so userspace can receive it later.

## Dependencies
This file depends on VMCI public definitions/API types, Linux RCU/list/spinlock/kref/waitqueue/cred/highmem primitives, and local VMCI modules: `vmci_queue_pair`, `vmci_datagram`, `vmci_doorbell`, `vmci_driver`, and `vmci_event`.

## Integration Points
- Called by `vmci_host.c` when userspace initializes or closes `/dev/vmci` contexts and receives datagrams/notifications.
- Called by `vmci_datagram.c` to enqueue datagrams into VM contexts.
- Called by `vmci_queue_pair.c` to register and unregister queue-pair ownership on contexts.
- Called by `vmci_doorbell.c` and host ioctls for doorbell creation/destruction/notification.
- Exports `vmci_context_get_priv_flags()` and `vmci_is_context_owner()` for external VMCI clients.

## Risks
- Context lookup is inherently racy if callers only check existence; the source explicitly notes `vmci_ctx_exists()` is not sufficient for durable decisions.
- Queue accounting and notify flag updates rely on holding `context->lock`; new paths must preserve that locking or userspace can miss wakeups.
- Destruction invokes queue-pair detach and event dispatch during final release; ordering changes can leak resources or notify peers after state is gone.
- Checkpoint restore supports only notification state and obsolete well-known state handling, so callers must not assume full context state restoration.
- `vmci_ctx_rcv_notifications_release()` assumes a valid context from `vmci_ctx_get()` and immediately locks it; misuse with a destroyed CID would be dangerous.

## Test/Build Signals
- Kernel build coverage should compile VMCI with `CONFIG_VMWARE_VMCI` and exercise symbol exports to catch header/API mismatches.
- Runtime signals include `/dev/vmci` context creation/destruction, datagram send/receive, poll wakeups, pending doorbell notification receive, and queue-pair cleanup on process exit.
- Stress tests should target concurrent context creation/destruction, datagram queue limit enforcement, context-removal event subscriptions, and failed notification copy-back paths.
