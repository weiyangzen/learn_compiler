# Research: sources/linux/drivers/scsi/bnx2i/bnx2i_iscsi.c

## Purpose

`bnx2i_iscsi.c` is the main libiscsi/SCSI transport integration file for the QLogic/Broadcom NetXtreme II iSCSI offload driver. It binds kernel iSCSI sessions and connections to CNIC-backed TCP/iSCSI hardware endpoints, allocates per-HBA and per-session DMA resources, maps SCSI scatterlists into firmware buffer descriptors, and exposes the `struct iscsi_transport` callbacks used by the iSCSI class.

## Important APIs and Data Structures

- Global transport objects: `bnx2i_scsi_xport_template`, `bnx2i_iscsi_transport`, and `bnx2i_host_template` are the externally visible integration points with the SCSI and iSCSI layers.
- `struct bnx2i_hba` is allocated as private data behind a `Scsi_Host` by `iscsi_host_alloc()` and carries CNIC, PCI, queue, endpoint-list, timeout, and DMA state.
- `struct bnx2i_endpoint` wraps `struct iscsi_endpoint` private data and tracks offload state, CNIC socket pointer, firmware CID, iSCSI CID, wait queue, active command count, and list membership.
- `struct bnx2i_conn` is the driver-private side of a libiscsi connection; it references its endpoint, HBA, command cleanup completion, and login/generic-PDU DMA buffers.
- `struct bnx2i_cmd` is the per-task private command state. It owns an `io_bdt` buffer descriptor table, SCSI command pointer, connection pointer, and firmware request template.
- CID management uses `hba->cid_que.cid_que` as a ring of free iSCSI CIDs and `hba->cid_que.conn_cid_tbl` as the completion-time CID-to-connection lookup table.
- Endpoint lifecycle lists are `ep_ofld_list`, `ep_active_list`, and `ep_destroy_list`, protected by `hba->ep_rdwr_lock`.
- Core callbacks provided to libiscsi include `bnx2i_session_create`, `bnx2i_session_destroy`, `bnx2i_conn_create`, `bnx2i_conn_bind`, `bnx2i_conn_destroy`, `bnx2i_conn_start`, `bnx2i_task_xmit`, `bnx2i_ep_connect`, `bnx2i_ep_poll`, `bnx2i_ep_disconnect`, `bnx2i_cleanup_task`, and parameter/stat accessors.

## Control Flow

HBA allocation starts in `bnx2i_alloc_hba()`: it creates a SCSI host, caches PCI and netdev identity from the CNIC device, identifies chip capabilities, maps device registers when needed, allocates the middle-path dummy BDT, initializes endpoint lists and locks, creates the free CID queue, sets queue-size defaults, initializes timeouts, and registers the host via `iscsi_host_add()`. `bnx2i_free_hba()` reverses this by removing the host, unmapping registers, dropping the PCI reference, freeing DMA tables, releasing CID memory, and freeing the iSCSI host.

Endpoint connection setup flows through `bnx2i_ep_connect()`. If no specific `Scsi_Host` is supplied it asks CNIC route selection to find a capable adapter. With `net_dev_lock` held, it checks adapter state and CID availability, allocates an iSCSI endpoint, allocates a CID and queue-pair resources, sends a connection offload request, waits on `ofld_wait` for firmware/CNIC completion, creates a CNIC socket, starts the TCP connect, moves the endpoint to the active list, and maps endpoint doorbell registers. Failures unwind through teardown, queue-pair cleanup, CID release, and endpoint destruction.

Session and connection creation are layered on top of endpoints. `bnx2i_session_create()` clamps `cmds_max` to hardware send-queue limits, calls `iscsi_session_setup()`, then allocates a DMA BDT for every session task. `bnx2i_conn_create()` calls `iscsi_conn_setup()` and allocates login/generic-PDU DMA buffers. `bnx2i_conn_bind()` looks up the endpoint handle, rejects stale or peer-closed endpoint states, runs `iscsi_conn_bind()`, verifies HBA ownership, links endpoint and connection private data, binds the iSCSI CID lookup table, performs queue initialization, and arms CQ event coalescing.

Transmit flow enters at `bnx2i_task_xmit()`. Management tasks without `scsi_cmnd` go through `bnx2i_mtask_xmit()` and `bnx2i_iscsi_send_generic_request()`, which dispatch login, NOP-Out, logout, TMF, and text PDUs to lower send helpers. SCSI commands build a firmware WQE template, set opcode and ITT type, map the SCSI SG list with `scsi_dma_map()`, copy the CDB/LUN fields, compute write-data BD offsets for immediate/unsolicited/solicited data, fall back to the middle-path dummy BDT for zero-BD commands, and send the request with `bnx2i_send_iscsi_scsicmd()`.

Disconnect and cleanup flow is split between TCP teardown and iSCSI-context destruction. `bnx2i_hw_ep_disconnect()` decides whether TCP is still active, chooses close or abort based on session logout state and endpoint state, waits for disconnect completion, removes the endpoint from the active list, and calls `bnx2i_tear_down_conn()`. `bnx2i_tear_down_conn()` destroys the CNIC socket, sends context destroy to firmware, waits for cleanup completion, and removes the endpoint from the destroy list. `bnx2i_ep_disconnect()` wraps this with state waits, adapter-age checks, queue-pair/resource release, endpoint free, and EH wakeup.

## Dependencies

- Kernel SCSI core: `Scsi_Host`, `scsi_host_template`, queue depth handling, SCSI error handlers, scatterlist DMA mapping, and `scsi_cmnd`.
- libiscsi and iscsi transport class: `iscsi_session_setup()`, `iscsi_conn_setup()`, `iscsi_create_endpoint()`, `iscsi_queuecommand`, parameter handling, session recovery, and task cleanup.
- CNIC offload interface: route selection, socket create/connect/close/abort/destroy, path update messages, and hardware context offload/destroy helpers declared outside this file.
- PCI/DMA APIs: `pci_iomap()`, `pci_dev_get/put()`, coherent DMA allocation, and DMA addresses stored in firmware BDs.
- Driver-local definitions and helpers in `bnx2i.h`, including endpoint states, chip-type flags, send helpers, queue-resource helpers, timers, and statistics macros.

## Integration Points

- The SCSI host template exposes this driver as `"QLogic Offload iSCSI Initiator"` with `queuecommand = iscsi_queuecommand`, libiscsi error handlers, target allocation, queue limits, scatter-gather size, and `bnx2i_dev_groups` sysfs attributes.
- `bnx2i_iscsi_transport` is the primary iSCSI-class contract. Userspace iSCSI tools drive this file through session, connection, endpoint, parameter, stats, path, and recovery callbacks.
- Completion/interrupt code in other bnx2i files uses `bnx2i_get_conn_from_id()`, `bnx2i_find_ep_in_ofld_list()`, `bnx2i_find_ep_in_destroy_list()`, and endpoint states to finish asynchronous offload operations.
- CNIC state and networking integration are coordinated by `hba->cnic`, `hba->netdev`, `hba->reg_with_cnic`, and `bnx2i_check_route()`.
- `bnx2i_drop_session()` notifies iscsid through `iscsi_session_failure()` when lower-layer failure requires recovery.

## Risks

- CID allocation/free and endpoint list movement are stateful and cross asynchronous firmware/CNIC completions; wrong ordering can leak CIDs, leave stale CID-to-connection table entries, or lose completions.
- Several waits use `wait_event_interruptible()` followed by `flush_signals(current)`, so signal behavior is deliberately suppressed after waits and must be considered when changing blocking paths.
- DMA ownership is split between SCSI SG mappings, per-command coherent BDTs, login buffers, middle-path buffers, and queue-pair resources. Error unwinds must preserve the exact allocation order.
- `bnx2i_map_scsi_sg()` has `BUG_ON()` checks for too many BDs and byte-count mismatches, making bad assumptions fatal rather than recoverable.
- Endpoint states differ between 57710 and older chips, especially around RST handling and RQ behavior; cleanup changes must preserve chip-specific branches.
- Sysfs-exposed queue-size changes affect session task preallocation assumptions and are blocked only by `ofld_conns_active`.

## Test and Build Signals

- Build coverage comes from compiling the bnx2i driver with SCSI, libiscsi, and CNIC support; this file depends on symbols declared in `bnx2i.h` and implemented by the rest of the bnx2i driver.
- Functional signals include successful `iscsi_host_add()`, `iscsi_session_setup()`, endpoint connect/poll/bind/start from iscsid, and I/O completing through `bnx2i_task_xmit()`.
- Failure-path tests should exercise route rejection, no-CID conditions, firmware offload timeout/failure, CNIC socket create/connect failure, login-resource allocation failure, command cleanup timeout, and disconnect during adapter shutdown.
- Runtime diagnostics are primarily kernel log messages, endpoint state transitions, iSCSI connection stats, and SCSI error-recovery behavior.
