# Research: sources/linux/drivers/scsi/qedi/qedi_iscsi.h

## Purpose

`qedi_iscsi.h` defines the qedi iSCSI transport private state shared by the qedi driver implementation files. It provides endpoint state bits, default TCP/iSCSI offload parameters, MTU/header constants, and the key per-endpoint, per-connection, per-task, and TMF work structures used by qedi's libiscsi integration.

## Important APIs and Data Structures

- `ISCSI_MAX_SESS_PER_HBA`, MTU constants, keepalive defaults, window defaults, and TCP/IP header length constants define the driver defaults used when constructing firmware offload parameters.
- The `EP_STATE_*` enum values encode endpoint lifecycle and error states: idle, acquire/offload/disconnect/cleanup starts and completions, TCP FIN/RST, logout progress, cleanup/offload/connect failures, timeout, and no-offload state.
- `struct qedi_endpoint` is the transport endpoint private object. It stores addresses, ports, VLAN, PMTU, MAC addresses, IP type, wait queues, driver/FW CIDs, firmware doorbell, SQ/PBL DMA resources, a back-pointer to `qedi_conn`, and an offload work item.
- `struct generic_pdu_resc` contains DMA-backed request/response buffers and BD tables used for login, logout, NOP, TMF, and text PDUs.
- `struct qedi_conn` links libiscsi connection objects to qedi context and endpoint state. It also owns active command tracking, command cleanup accounting, login PDU resources, TMF work lists, wait queues, and disconnect/recovery flags.
- `struct qedi_cmd` is the per-task private command object used by libiscsi. It holds the iSCSI header, SCSI command pointer, scatter-gather table, firmware task context, sense buffer, task pointer, TMF response/work metadata, and CQE work object.
- `struct qedi_work_map` records queued TMF work associations between qedi commands, iscsi tasks, and runtime task IDs.

## Control Flow

This header does not implement control flow directly, but its structures define the state transitions implemented by `qedi_iscsi.c` and `qedi_main.c`. Endpoints move through offload, connection, disconnect, and cleanup states using the `EP_STATE_*` constants and wait queues. Connections bind endpoint CIDs into qedi lookup tables and carry command cleanup/TMF state used during disconnect and recovery. Tasks are allocated as libiscsi session command private data and populated as they are transmitted, completed, cleaned up, or retried.

## Dependencies

- Includes `<linux/socket.h>` and `<linux/completion.h>` for networking address state and synchronization primitives.
- Includes `qedi.h` for the main HBA context, qedi work structures, hardware queue constants, and driver-wide definitions.
- Uses kernel types such as `dma_addr_t`, `wait_queue_head_t`, `work_struct`, `list_head`, `spinlock_t`, and `atomic_t`.
- Uses SCSI/iSCSI firmware-facing structures such as `struct iscsi_hdr`, `struct iscsi_wqe`, `struct scsi_sge`, `struct iscsi_task_context`, and `struct iscsi_tm_rsp`.

## Integration Points

- `qedi_iscsi.c` allocates, initializes, and tears down `qedi_endpoint`, `qedi_conn`, `generic_pdu_resc`, and `qedi_cmd` instances.
- `qedi_main.c` uses endpoint and command fields while queuing firmware CQEs, resolving task IDs, allocating send queues, and handling firmware events.
- Other qedi protocol files use `qedi_cmd` and `qedi_conn` to build WQEs and handle completions.
- The libiscsi transport layer stores these objects in `dd_data` fields of sessions, connections, endpoints, and tasks.

## Risks

- State values are bit-like but stored as a plain `int`; some code compares exact states while other logic may expect flags, so mixing bitwise and exact-state semantics would be risky.
- DMA buffer pointers and DMA addresses in `generic_pdu_resc`, `qedi_io_bdt`, and `qedi_endpoint` must remain paired and freed along the same ownership path.
- `qedi_conn` has multiple locks (`list_lock`, `tmf_work_lock`) and wait queues; users must preserve lock ordering across I/O completion, TMF cleanup, and disconnect.
- `QEDI_CID_RESERVED` is a magic invalid/reserved connection ID value and must not collide with valid firmware CIDs.

## Test and Build Signals

- Compile-time coverage comes from all qedi implementation files that include this header. Type or field changes will surface broadly across qedi transport, completion, and protocol send paths.
- Runtime validation should watch endpoint state transitions, CID table lookup correctness, command cleanup counters, TMF work draining, and DMA resource lifetime.
- Static analysis should check uninitialized structure fields because these structs are frequently allocated as private blobs and then manually initialized.
