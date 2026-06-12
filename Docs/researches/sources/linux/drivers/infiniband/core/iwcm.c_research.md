# Research: sources/linux/drivers/infiniband/core/iwcm.c

## Purpose

`iwcm.c` implements the iWARP Connection Manager. It exposes the kernel CM API for creating, listening, connecting, accepting, rejecting, disconnecting, and destroying iWARP connection IDs; translates provider upcalls into serialized workqueue callbacks; coordinates QP state/reference handling; and integrates with the iWARP Port Mapper over RDMA netlink.

## Important APIs/Data Structures

- Public APIs include `iw_create_cm_id()`, `iw_destroy_cm_id()`, `iw_cm_listen()`, `iw_cm_connect()`, `iw_cm_accept()`, `iw_cm_reject()`, `iw_cm_disconnect()`, `iw_cm_init_qp_attr()`, and `iwcm_reject_msg()`.
- `struct iwcm_id_private` from `iwcm.h` stores the public `iw_cm_id`, CM state, flags, associated QP, waitqueue, spinlock, refcount, and preallocated work list.
- `struct iwcm_work` carries queued CM events through `iwcm_wq`.
- State values are `IDLE`, `LISTEN`, `CONN_RECV`, `CONN_SENT`, `ESTABLISHED`, `CLOSING`, and `DESTROYING`.
- Flags include `IWCM_F_DROP_EVENTS` and `IWCM_F_CONNECT_WAIT`.
- `iwcm_nl_cb_table` registers IWPM netlink callbacks for PID registration, mapping, remote info, errors, mapinfo replay, and hello negotiation.

## Control Flow

`iw_create_cm_id()` allocates a private CM object, initializes public callbacks used by providers, sets the state to idle, and initializes locking, references, waitqueue, completion, and work list. Listen and connect paths preallocate work entries because provider event upcalls may occur in interrupt context and cannot depend on allocation.

Passive listening starts in `iw_cm_listen()`: it allocates backlog-sized work entries, transitions idle to listen, maps the local address through IWPM if available, and calls provider `iw_create_listen()`. Incoming `CONNECT_REQUEST` events are posted by `cm_event_handler()` to `iwcm_wq`, then `cm_conn_req_handler()` creates a child CM ID, resolves original remote address information from IWPM when possible, transitions the child to `CONN_RECV`, allocates passive work entries, and invokes the consumer callback. Callback failure rejects and destroys the child.

Active connect starts in `iw_cm_connect()`: it allocates four work entries, sets `CONNECT_WAIT`, validates idle state, gets and references the QP, transitions to `CONN_SENT`, maps local and remote addresses via IWPM, and calls provider `iw_connect()`. The provider's `CONNECT_REPLY` event is handled by `cm_conn_rep_handler()`, which clears wait state, transitions to established on success or idle on failure, updates mapped addresses, drops QP references on failure, calls the consumer callback, and wakes waiters.

Accept and reject operate only from `CONN_RECV`. Accept gets the provider QP, references it, calls provider `iw_accept()`, and waits for the later `ESTABLISHED` event to clear `CONNECT_WAIT`. Reject transitions back to idle and calls provider `iw_reject()`.

Disconnect transitions established IDs to closing and modifies the QP to ERR for abrupt disconnects or SQD for graceful close. Close events detach the QP and return to idle. Destroy sets `DROP_EVENTS`, waits for active connect/accept downcalls, tears down listen state or rejects pending inbound requests, drops QP references, and removes IWPM mappings.

Module init calls `iwpm_init()`, creates an ordered workqueue, registers `net/iw_cm/default_backlog`, and registers RDMA netlink callbacks. Cleanup unregisters callbacks and sysctl, destroys the workqueue, and exits IWPM.

## Dependencies

The file depends on RDMA iWARP CM headers, address helpers, IWPM port mapping, RDMA netlink, QP modification, sysctl, workqueues, spinlocks, refcounts, waitqueues, and completions. Provider devices must implement iWARP-specific operations such as `iw_create_listen`, `iw_destroy_listen`, `iw_connect`, `iw_accept`, `iw_reject`, `iw_get_qp`, `iw_add_ref`, and `iw_rem_ref`.

## Integration Points

- RDMA/iWARP ULPs use the exported CM APIs and receive events through their `iw_cm_handler`.
- Low-level iWARP providers call `cm_id->event_handler` from their interrupt or completion context.
- IWPM integration maps local and remote socket addresses and replays mapping information through `iwpm_msg.c` and `iwpm_util.c`.
- QP state integration uses `ib_modify_qp()` and provider QP lookup/reference hooks.
- Users can tune passive listen backlog through the `net/iw_cm/default_backlog` sysctl.

## Risks

- State transitions are protected by `cm_id_priv->lock`, but provider downcalls happen outside the lock; `IWCM_F_CONNECT_WAIT` and the waitqueue are essential to avoid destroy/disconnect races.
- Work entries are preallocated; backlog exhaustion on a listening ID can cause `cm_event_handler()` to return `-ENOMEM`, leaving rejection to the provider.
- Callback functions can request object destruction by returning nonzero from workqueue context, so reference accounting in `cm_work_handler()` is sensitive.
- `copy_private_data()` uses `GFP_ATOMIC` for event private data, and failure drops the event with `-ENOMEM`.
- IWPM absence is treated as nonfatal in mapping paths, so code must handle mapped and unmapped address equality.

## Test/Build Signals

- Build requires iWARP CM, IWPM, RDMA netlink, sysctl, and provider operation declarations.
- Runtime tests should cover active connect success and reject, passive listen/accept/reject, callback-requested destruction, concurrent disconnect and provider close, destroy during connect/accept wait, and IWPM unavailable mode.
- Event-path tests should force work-list exhaustion and private-data allocation failure.
