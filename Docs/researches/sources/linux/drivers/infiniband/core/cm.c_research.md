# Research: sources/linux/drivers/infiniband/core/cm.c

## Purpose

`cm.c` implements the InfiniBand Connection Manager module. It owns CM IDs, listen service matching, connection request/reply handshakes, disconnects, SIDR service resolution, alternate path migration messages, duplicate/stale connection detection, CM MAD send/receive handling, per-port counters, and client registration with RDMA devices.

## Important APIs and Data Structures

Public/exported APIs include:

- `ibcm_reject_msg()` maps reject reason codes to readable text.
- `ib_create_cm_id()` and `ib_destroy_cm_id()` manage CM IDs.
- `ib_cm_listen()` and `ib_cm_insert_listen()` create service listeners.
- Send APIs: `ib_send_cm_req()`, `ib_send_cm_rep()`, `ib_send_cm_rtu()`, `ib_send_cm_dreq()`, `ib_send_cm_drep()`, `ib_send_cm_rej()`, `ib_prepare_cm_mra()`, `ib_send_cm_sidr_req()`, and `ib_send_cm_sidr_rep()`.
- `ib_cm_notify()` handles user notifications such as communication established and path migration.
- `ib_cm_init_qp_attr()` fills QP attributes for INIT/RTR/RTS transitions from CM state.

Core structures:

- Global `struct ib_cm cm` owns the device list, listener RB tree, remote QP/ID/SIDR RB trees, local ID xarray, timewait list, random ID operand, and CM workqueue.
- `struct cm_device` wraps an `ib_device`, per-port `cm_port` pointers, MAD-agent lock, ack delay, and teardown flag.
- `struct cm_port` holds regular and reply MAD agents, port number, and atomic counters grouped by transmit, retries, receive, and duplicates.
- `struct cm_av` stores a CM address vector: port, AH attributes, datapath DLID, P_Key index, and timeout.
- `struct cm_work` is the deferred event/work item carrying received MADs, local/remote IDs, CM event payload, and optional path records.
- `struct cm_timewait_info` tracks remote CA/QPN/ID keys during timewait to reject duplicates and stale connections.
- `struct cm_id_private` extends public `ib_cm_id` with locks, refcounting, active message, timewait data, address vectors, QP parameters, private data, queued work, and ECE fields.

## Control Flow

Module initialization sets up global locks, RB trees, xarray, random local-ID operand, the timewait list, and the `ib_cm` workqueue, then registers `cm_client`. `cm_add_one()` is called for RDMA devices, allocates a `cm_device`, registers per-port sysfs counter groups, creates CM MAD agents on GSI QP for CM-capable ports, creates a reply-only agent, sets `IB_PORT_CM_SUP`, and adds the device to the global list. `cm_remove_one()` reverses this sequence, marks the device going down, flushes CM work, unregisters agents, removes counters, and clears the port capability.

CM ID creation allocates `cm_id_private`, initializes state to `IB_CM_IDLE`, allocates a local ID from the xarray, masks it with `cm.random_id_operand`, and stores it in `cm.local_id_table`. Listen calls insert IDs into `cm.listen_service_table`, with optional listener sharing in `ib_cm_insert_listen()`.

Active connection setup starts at `ib_send_cm_req()`. It validates parameters, creates timewait tracking, builds primary and alternate address vectors from path records and GID attributes, stores QP/path settings, allocates a private send MAD, formats a REQ, posts it, and moves state from `IDLE` to `REQ_SENT`.

Passive connection setup begins in `cm_recv_handler()`, which maps incoming CM MAD attribute IDs to `ib_cm_event_type`, allocates a `cm_work`, and queues it on `cm.wq`. `cm_work_handler()` dispatches to message-specific handlers. `cm_req_handler()` allocates a new CM ID, initializes remote and path data from the REQ, creates response AVs, inserts remote ID/QPN timewait keys to detect duplicates and stale connections, finds a matching listener, finalizes the ID into the xarray, and queues an `IB_CM_REQ_RECEIVED` callback.

The normal connection handshake proceeds through:

1. Listener callback receives REQ and calls `ib_send_cm_rep()`, moving to `REP_SENT`.
2. Active side receives REP in `cm_rep_handler()`, validates state, inserts remote keys, updates responder/initiator resources and QP numbers, cancels the REQ MAD, and queues `REP_RECEIVED`.
3. Active side calls `ib_send_cm_rtu()`, posts RTU, saves private data, and moves to `ESTABLISHED`.
4. Passive side receives RTU in `cm_rtu_handler()`, cancels REP, moves to `ESTABLISHED`, and queues the event.

Disconnects use DREQ/DREP. `ib_send_cm_dreq()` sends DREQ from `ESTABLISHED` and moves to `DREQ_SENT`; `cm_dreq_handler()` handles inbound DREQ, including duplicate DREQs in timewait; `ib_send_cm_drep()` and `cm_send_drep_locked()` send DREP and enter timewait; `cm_drep_handler()` enters timewait after receiving DREP.

Reject and MRA paths are state-sensitive. `ib_send_cm_rej()` resets to idle or enters timewait depending on current state. `ib_prepare_cm_mra()` prepares state for a delayed reply, while `cm_mra_handler()` modifies outstanding MAD timeout and updates MRA states.

SIDR service resolution has a separate flow. `ib_send_cm_sidr_req()` sends a SIDR_REQ from idle. `cm_sidr_req_handler()` creates a transient CM ID, checks duplicate SIDR requests, finds a listener, invokes the listener callback directly, or sends unsupported SIDR_REP if no listener matches. `ib_send_cm_sidr_rep()` sends the reply and removes the transient SIDR RB node. `cm_sidr_rep_handler()` completes the active side and returns to idle.

Alternate path migration is handled by LAP/APR messages for non-RoCE links. `cm_lap_handler()` validates and queues alternate path events, while `cm_apr_handler()` completes LAP state and cancels outstanding LAP sends.

Send completions go through `cm_send_handler()`, update counters, and invoke `cm_process_send_error()` for private messages. Send failures are translated into CM error events and state cleanup. User callbacks are serialized per CM ID through `cm_queue_work_unlock()` and `cm_process_work()`.

## Dependencies

- RDMA headers: `<rdma/ib_cm.h>`, `<rdma/ib_cache.h>`, `<rdma/ib_sysfs.h>`, and path/AH/GID helpers reachable through local core headers.
- Local files: `cm_msgs.h` for CM message field helpers and `cm_trace.h` for tracepoints.
- MAD subsystem: `ib_register_mad_agent()`, `ib_create_send_mad()`, `ib_post_send_mad()`, `ib_cancel_mad()`, `ib_modify_mad()`, send/receive callbacks, and MAD completion structures.
- RDMA address and path helpers: `ib_init_ah_attr_from_path()`, `ib_init_ah_attr_from_wc()`, `rdma_create_ah()`, `rdma_destroy_ah()`, `rdma_move_ah_attr()`, `rdma_ah_get_dlid()`, `rdma_find_gid()`, `ib_find_cached_pkey()`, and `rdma_query_gid()`.
- Kernel infrastructure: modules, workqueues, xarray, rbtrees, spinlocks, rwlocks, completions, refcounts, krefs, sysfs attribute groups, RCU freeing, and random bytes.

## Integration Points

- Registers as an `ib_client` named `cm`; device add/remove callbacks wire CM support into every CM-capable RDMA port.
- Exposes the kernel CM API consumed by upper-layer protocols that need connection establishment, service resolution, QP attribute initialization, and state notifications.
- Integrates with the RDMA MAD layer for wire protocol transport over GSI QP.
- Integrates with the RDMA cache for P_Key and GID/path resolution during REQ/SIDR handling and QP setup.
- Publishes per-port CM counters through RDMA port sysfs groups: `cm_tx_msgs`, `cm_tx_retries`, `cm_rx_msgs`, and `cm_rx_duplicates`.
- Emits tracepoints through `cm_trace.h` at send, duplicate, error, and unexpected-state sites.

## Risks

- State transitions are complex and highly concurrent. Correctness depends on consistent use of `cm_id_priv->lock`, `cm.lock`, `cm.device_lock`, refcounts, xarray visibility, and queued work serialization.
- Timewait and duplicate detection rely on remote ID/QPN RB trees; missed removal or incorrect insertion can reject valid connections or accept stale duplicates.
- MAD send error handling must distinguish stale completions, successful completions, flushed work requests, and real send failures.
- `cm_destroy_id()` may wait for references with a timeout based on retry settings; incorrect refcount handling can lead to delayed destruction warnings.
- Device teardown is delicate: receive handlers check `going_down`, remove paths flush the workqueue, and MAD agent pointers are nulled under `mad_agent_lock`.
- LAP/APR support explicitly rejects RoCE; callers expecting alternate path migration over RoCE will receive errors.
- Many field operations use network-byte-order macros and IBTA bitfield accessors; incorrect byte order changes can silently break wire compatibility.

## Test and Build Signals

- Build coverage validates message field macros from `ibta_vol1_c12.h`, tracepoint names, RDMA CM API signatures, and sysfs group registration.
- Runtime counters should increase for each CM message type in transmit, retry, receive, and duplicate groups.
- Tracepoints such as `icm_send_req`, `icm_send_rep`, `icm_send_rej`, `icm_mad_send_err`, and unexpected-state error tracepoints provide protocol diagnostics.
- Functional tests should cover active/passive RC connection establishment, rejection, timeout/MRA behavior, DREQ/DREP disconnect, duplicate REQ/REP/DREQ handling, SIDR request/reply, device removal during queued work, and `ib_cm_init_qp_attr()` for INIT/RTR/RTS.
