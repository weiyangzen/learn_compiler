# Research: sources/linux/drivers/scsi/qedi/qedi_iscsi.c

## Purpose

`qedi_iscsi.c` implements the libiscsi/iscsi_transport-facing half of the QLogic FastLinQ iSCSI offload driver. It exposes the SCSI host template, the iSCSI transport operations, session and connection lifecycle handlers, endpoint offload/teardown logic, generic PDU transmission, task cleanup, path setup through userspace iSCSI offload messages, and firmware error recovery hooks.

## Important APIs and Data Structures

- `qedi_host_template` binds the driver into the SCSI midlayer with `iscsi_queuecommand`, libiscsi error handlers, `qedi_eh_host_reset`, queue limits, DMA boundary, scatter-gather limits, and qedi sysfs host groups.
- `qedi_iscsi_transport` is the central transport vtable. It provides session/connection creation and destruction, parameter accessors, `xmit_task`, `cleanup_task`, endpoint connect/poll/disconnect, path setup, and visibility filtering for iscsi sysfs attributes.
- `qedi_session_create()` creates an `iscsi_cls_session`, clamps `cmds_max` to hardware send-queue limits, and allocates per-task `struct qedi_cmd` resources.
- `qedi_conn_create()`, `qedi_conn_bind()`, `qedi_conn_start()`, and `qedi_conn_destroy()` allocate login DMA buffers, attach libiscsi connections to qedi endpoints, update firmware connection parameters, and tear down login resources.
- `qedi_endpoint` instances are allocated as `iscsi_endpoint` private data and carry destination/source addresses, MACs, port IDs, SQ/PBL resources, doorbell state, firmware CIDs, wait queues, and asynchronous offload work.
- `qedi_conn` instances are connection private state. They link libiscsi objects to endpoints, carry active command lists, login generic PDU buffers, TMF work tracking, cleanup counters, and recovery flags.
- `qedi_cmd` task private state is initialized through the session command pool and is used for SCSI I/O, management tasks, firmware task IDs, scatter-gather BD tables, sense buffers, TMF work, and CQE completion work.

## Control Flow

Session setup starts at `qedi_session_create()`, which validates an endpoint, derives the owning `Scsi_Host`, clamps the command count, calls `iscsi_session_setup()`, and then allocates coherent DMA resources for every task. Destroy reverses this with `qedi_destroy_cmd_pool()` and `iscsi_session_teardown()`.

Connection setup starts with `qedi_conn_create()` and login resource allocation. `qedi_conn_bind()` looks up the `transport_fd` endpoint, rejects endpoints that already saw FIN/RST states, binds through libiscsi, copies firmware and driver CIDs into `qedi_conn`, places the connection into `qedi->cid_que.conn_cid_tbl`, and initializes TMF synchronization.

Endpoint connect begins in `qedi_ep_connect()`. It rejects recovery/offline/link-down cases, creates an `iscsi_endpoint`, allocates a send queue with `qedi_alloc_sq()`, acquires a firmware connection through `qedi_ops->acquire_conn()`, stores it in `qedi->ep_tbl`, and sends an `ISCSI_KEVENT_PATH_REQ` to userspace path resolution. `qedi_set_path()` later receives MAC/source address/MTU/VLAN information, allocates or reserves a local port ID, updates the host source IP, and queues `qedi_offload_work()`. The work item calls `qedi_iscsi_offload_conn()` and waits for firmware to report `EP_STATE_OFLDCONN_COMPL`.

Normal I/O enters through `qedi_task_xmit()`. It blocks transmission when the HBA is shutting down or I/O is blocked, initializes `qedi_cmd`, sends management tasks through `qedi_mtask_xmit()` and generic PDU helpers, and sends SCSI I/O through `qedi_iscsi_send_ioreq()` from another qedi file. Generic PDUs prepare request/response BD tables and dispatch login, NOP-Out, logout, TMF, and text PDUs to qedi send helpers.

Disconnect is handled by `qedi_ep_disconnect()`. It flushes pending offload work, waits for firmware cleanup/TMF work to drain, handles recovery and `qedi_do_not_recover` cases, optionally clears the send queue for active commands, removes doorbell recovery, destroys/releases the firmware connection, unmaps the endpoint from `ep_tbl` and `conn_cid_tbl`, frees the local port ID and send queue, clears back-pointers, decrements `num_offloads`, and destroys the iscsi endpoint.

Firmware iSCSI/TCP errors call `qedi_process_iscsi_error()` or `qedi_process_tcp_error()`. These map error codes to log messages and typically call `qedi_start_conn_recovery()`, which triggers `iscsi_conn_failure()` for online sessions.

## Dependencies

- Linux SCSI midlayer and libiscsi: `Scsi_Host`, `scsi_host_template`, `iscsi_transport`, `iscsi_cls_session`, `iscsi_cls_conn`, `iscsi_task`, error handlers, endpoint helpers, and sysfs parameter helpers.
- qedi internal headers: `qedi.h`, `qedi_iscsi.h`, and `qedi_gbl.h` provide context structures, constants, logging, send helpers, queue allocation APIs, and global transport declarations.
- qed firmware/common operations: `qedi_ops->acquire_conn`, `release_conn`, `offload_conn`, `update_conn`, `destroy_conn`, `get_stats`, LL2 transmit, and doorbell recovery registration.
- Kernel DMA and networking APIs: coherent DMA allocation, `sk_buff`, VLAN tagging, Ethernet address helpers, IPv4/IPv6 socket address parsing, wait queues, workqueues, and spinlocks.

## Integration Points

- The SCSI midlayer calls `qedi_host_template` hooks for queueing and error handling.
- open-iscsi/libiscsi calls the `qedi_iscsi_transport` hooks for endpoint, session, connection, parameter, and task operations.
- Userspace iSCSI offload tooling participates through `iscsi_offload_mesg()` path requests and `set_path`, including LL2 transmit for host-generated packets.
- `qedi_main.c` registers `qedi_iscsi_transport`, allocates qedi context resources, handles firmware events, and provides queue/task helpers used here.
- Other qedi files provide the actual WQE builders such as `qedi_send_iscsi_login()`, `qedi_send_iscsi_nopout()`, `qedi_send_iscsi_ioreq()`, `qedi_clearsq()`, and scatter-gather unmap logic.

## Risks

- Endpoint and connection state is spread across `ep_tbl`, `conn_cid_tbl`, libiscsi objects, firmware handles, and workqueue callbacks; ordering mistakes can become use-after-free or stale-CID bugs.
- `qedi_set_path()` trusts asynchronous path data to drive MTU, MAC, VLAN, and local port allocation. Invalid or late path data can abort offload or leak reserved local port state if cleanup paths diverge.
- Disconnect waits for TMF cleanup with a polling sleep loop while also coordinating recovery/shutdown flags, so hangs in firmware cleanup accounting can delay teardown.
- Doorbell recovery registration must be paired with deletion. Offload failure and disconnect paths must preserve that pairing.
- Generic login PDU DMA buffers are per-connection and reused; size/count handling around `task->data_count` and `ISCSI_DEF_MAX_RECV_SEG_LEN` is security sensitive.
- The visible source contains anomalies such as duplicated `qedi_alloc_sget()` text and an extra closing brace in the disconnect region, which are build-risk signals in this subset.

## Test and Build Signals

- Build coverage should include the qedi module with SCSI, libiscsi, QED iSCSI, PCI, and networking dependencies enabled.
- Functional smoke signals are transport registration, PCI probe from `qedi_main.c`, successful `ep_connect`/`set_path`/offload completion, session login, SCSI I/O submission/completion, and endpoint disconnect without leaked CIDs or task IDs.
- Error-path tests should exercise link-down connect rejection, invalid MAC path setup, MTU changes through `qedi_reset_host_mtu()`, firmware iSCSI/TCP error events, host reset recovery, and shutdown/recovery disconnect paths.
- Static analysis should focus on DMA lifetime, `ep_tbl`/`conn_cid_tbl` bounds, wait queue state transitions, copied PDU payload sizes, and the suspicious duplicated/brace text present in this file.
