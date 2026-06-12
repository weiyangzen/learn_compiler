# Research: sources/linux/drivers/scsi/libiscsi.c

## Purpose

`libiscsi.c` is the generic iSCSI initiator library used by transport drivers that plug into the Linux SCSI/iSCSI transport class. It owns common session, connection, task, command queueing, PDU completion, management task, timeout, and SCSI error-handling behavior while delegating wire-format details and socket/offload operations through `struct iscsi_transport` callbacks.

## Important APIs/Data Structures

- Exported queue helpers: `iscsi_conn_queue_xmit()` and `iscsi_conn_queue_recv()` schedule per-connection transmit and receive work on the iSCSI host workqueue.
- PDU/task APIs: `iscsi_prep_data_out_pdu()`, `iscsi_get_task()`, `iscsi_put_task()`, `iscsi_complete_scsi_task()`, `iscsi_conn_send_pdu()`, `iscsi_complete_pdu()`, `__iscsi_complete_pdu()`, `iscsi_verify_itt()`, `iscsi_itt_to_task()`, and `iscsi_itt_to_ctask()`.
- SCSI host template hooks: `iscsi_queuecommand()`, `iscsi_eh_cmd_timed_out()`, `iscsi_eh_abort()`, `iscsi_eh_device_reset()`, `iscsi_eh_recover_target()`, and `iscsi_eh_session_reset()`.
- Lifecycle APIs: `iscsi_host_alloc()`, `iscsi_host_add()`, `iscsi_host_remove()`, `iscsi_host_free()`, `iscsi_session_setup()`, `iscsi_session_remove()`, `iscsi_session_free()`, `iscsi_session_teardown()`, `iscsi_conn_setup()`, `iscsi_conn_bind()`, `iscsi_conn_start()`, `iscsi_conn_stop()`, `iscsi_conn_unbind()`, and `iscsi_conn_teardown()`.
- Parameter APIs: `iscsi_set_param()`, `iscsi_session_get_param()`, `iscsi_conn_get_param()`, `iscsi_host_get_param()`, and `iscsi_host_set_param()` expose negotiated and configured values to the transport class.
- Core state is in `struct iscsi_session`, `struct iscsi_conn`, `struct iscsi_task`, `struct iscsi_pool`, per-command `iscsi_cmd(sc)`, management TMF state, and connection queues `mgmtqueue`, `cmdqueue`, and `requeue`.

## Control Flow

SCSI commands enter through `iscsi_queuecommand()`. The function validates session readiness, connection state, transmit suspension, and CmdSN window availability, allocates an `iscsi_task`, and either prepares/transmits it inline or appends it to `conn->cmdqueue` for the transmit worker.

The transmit worker runs `iscsi_data_xmit()` repeatedly. It services an in-progress task first, prioritizes management PDUs, handles requeued data-out work, then prepares SCSI command PDUs via `iscsi_prep_scsi_cmd_pdu()` and calls the transport's `xmit_task()` hook. `iscsi_prep_scsi_cmd_pdu()` builds the SCSI command PDU, handles extended CDB AHS, immediate and unsolicited data accounting, protection state, CmdSN assignment, and task initialization.

Receive completion flows through `iscsi_complete_pdu()` under `session->back_lock` into `__iscsi_complete_pdu()`. The opcode dispatcher validates ITT, updates CmdSN windows, routes data-in and command responses to SCSI completion helpers, forwards login/text/logout/async events to the transport class, handles NOP-In/NOP-Out ping responses, and completes management tasks.

Timeout and recovery flow through transport timers and SCSI EH callbacks. `iscsi_eh_cmd_timed_out()` distinguishes commands making progress from potentially dead connections, uses NOP-Out pings as a transport liveness check, and decides whether to reset the command timer or let SCSI EH proceed. Abort, LU reset, target reset, and session reset paths serialize through `session->eh_mutex`, build TMF PDUs, wait for TMF state transitions, and fail or requeue affected tasks.

Lifecycle setup allocates hosts, sessions, task pools, login tasks, connection buffers, and class objects. Teardown removes class devices, stops timers/work, suspends queues, returns login tasks to the pool, frees negotiated strings, and drops module references.

## Dependencies

This file depends on Linux SCSI midlayer headers, the iSCSI protocol and transport class, TCP definitions for shared constants, `kfifo` for task pools, kernel workqueues/timers, spinlocks/mutexes, and trace events. It is transport-neutral but requires callback implementations in `struct iscsi_transport` for operations such as `alloc_pdu`, `init_pdu`, `xmit_task`, `xmit_pdu`, `cleanup_task`, `session_recovery_timedout`, and parameter handling.

## Integration Points

- SCSI midlayer: command queueing, timeout callbacks, error-handling entry points, target/session allocation, and command completion.
- iSCSI transport class: class session/connection objects, userspace-facing netlink/configuration, received PDU forwarding, and event notifications.
- Lower-level iSCSI drivers: TCP, iSER, and offload drivers reuse the common task/session logic and provide transport-specific PDU allocation, transmit, receive, and cleanup callbacks.
- Kernel workqueue/timer infrastructure: per-host workqueue for RX/TX workers and timers for TMF and transport ping timeouts.
- Sysfs/transport parameter exposure through exported get/set helpers.

## Risks

- Lock ordering is delicate: forward-path operations use `frwd_lock`, receive/completion uses `back_lock`, and EH adds `eh_mutex`. Incorrect callback behavior can deadlock or race task completion.
- Task lifetime depends on reference counts, task pool membership, `iscsi_cmd(sc)->task`, and transport cleanup callbacks. Double completion or leaked references can corrupt the command pool.
- CmdSN/ExpStatSN/ITT validation is central to protocol correctness; stale session age or malformed ITT values must not complete the wrong task.
- Recovery paths intentionally fail, requeue, or keep references to commands depending on session state. Regressions can cause hung SCSI commands during shutdown or reconnection.
- Data-out accounting for immediate, unsolicited, and R2T-driven writes must match negotiated burst limits; errors can produce protocol violations or silent data corruption.

## Test/Build Signals

- The file exports many `EXPORT_SYMBOL_GPL` APIs and should be built as part of the kernel iSCSI initiator support used by specific transports.
- Useful build signals are successful compilation of `drivers/scsi/libiscsi.o` and dependent iSCSI transports such as TCP.
- Runtime signals include successful login/logout, SCSI read/write I/O, NOP ping timeout handling, session recovery, abort/reset SCSI EH tests, and correct stats/parameter visibility through the iSCSI transport class.
- Lockdep, KASAN, and fault-injection around allocation failures, PDU rejects, connection loss, and command timeouts are important because most bugs manifest as races or lifetime errors.
