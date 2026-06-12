# Research: sources/linux/include/scsi/libiscsi.h

## Purpose
`libiscsi.h` defines the shared software iSCSI initiator library API. It provides task, connection, session, host, queue, timeout, and error-handler contracts used by TCP and offload iSCSI transports.

## Important APIs/Data Structures
- `struct iscsi_task` represents a command or management PDU, including BHS/AHS storage, ITT/CmdSN, LUN, unsolicited and R2T data tracking, SCSI command linkage, completion state, and driver-private data.
- `struct iscsi_conn` models a connection with class-device linkage, timers, sequence numbers, negotiated parameters, transmit/receive work, task queues, and MIB/custom statistics.
- `struct iscsi_session` owns login/recovery state, CmdSN windows, task pools, negotiated session parameters, locks, and the lead connection.
- `struct iscsi_host` carries host-level initiator identity, session accounting, state, and workqueue.
- Inline helpers cover task completion checks, padding, command private data, and next-header placement.
- Exported APIs cover SCSI EH handlers, queuecommand, host allocation, session and connection setup/teardown, parameter access, PDU completion, ITT lookup, task requeue/refcounting, and pool management.

## Control Flow
The SCSI midlayer submits commands through `iscsi_queuecommand()`, which maps command-private storage to an `iscsi_task`. Tasks move through free, pending, running, completed, abort, recovery, and requeue states while connection transmit work drains management and command queues. Receive paths complete PDUs through `iscsi_complete_pdu()` or `__iscsi_complete_pdu()`, update CmdSN windows, and complete SCSI tasks. Error handling uses the session EH mutex, TMF timer/state, and recovery timeout callbacks.

## Dependencies
The header depends on iSCSI protocol definitions (`iscsi_proto.h`, `iscsi_if.h`), SCSI command and transport class definitions, Linux timers, mutexes, waitqueues, workqueues, kfifo, and refcounts.

## Integration Points
It integrates with `scsi_host_template` through exported EH and queuecommand functions, with the iSCSI transport class through `iscsi_cls_session` and `iscsi_cls_conn`, and with transport implementations through `dd_data` fields and task callbacks defined in `scsi_transport_iscsi.h`.

## Risks
Session forward and backward lock ordering is explicitly documented and violations can deadlock. ITT age bits, command pool sizing, and management command limits must remain consistent. Recovery paths must coordinate connection suspension, task cleanup, and SCSI EH state or commands may complete twice or remain stuck.

## Test/Build Signals
Build signals include software iSCSI and offload transports compiling with the shared structures. Runtime signals include login, parameter negotiation, SCSI command submission, R2T/data-out handling, NOP/ping timeouts, TMF abort/reset paths, session recovery timeout handling, and statistics reporting.
