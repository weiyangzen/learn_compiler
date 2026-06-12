# Research: sources/linux/drivers/scsi/cxgbi/cxgb3i/cxgb3i.c

## Purpose
`cxgb3i.c` implements the Chelsio T3 iSCSI offload driver. It registers as a `cxgb3_client`, exposes an iSCSI transport backed by shared `libcxgbi`, manages offloaded TCP connection setup/teardown over CPL messages, sends and receives iSCSI PDUs, programs DDP page pods, and registers HBAs for each T3 adapter port.

## Important APIs/Data Structures
- Module parameters tune debug level, TCP receive/send windows, RX credit threshold, max connections, and source-port base.
- `t3_client` registers CPL handlers and adapter add/remove/event callbacks with the T3 offload layer.
- `cxgb3i_host_template` connects to the SCSI/iSCSI midlayer with `iscsi_queuecommand`, error handlers, queue depth, SG limits, and per-command size.
- `cxgb3i_iscsi_transport` delegates session, connection, PDU, task, endpoint, and stats operations mostly to `libcxgbi` and libiscsi helpers.
- `cxgb3i_cpl_handlers` maps CPL opcodes to handlers for active-open establish/reply, peer close, abort req/rpl, close reply, TX DMA ACK, and iSCSI header receive.
- DDP hooks include `ddp_set_map`, `ddp_clear_map`, `ddp_setup_conn_pgidx`, `ddp_setup_conn_digest`, and `cdev2ppm`.

## Control Flow
Module initialization prints the version, initializes the shared iSCSI transport via `cxgbi_iscsi_init()`, then registers `t3_client` with the T3 driver. When a T3 adapter opens, `cxgb3i_dev_open()` creates a `cxgbi_device`, copies adapter port/MTU/PCI metadata, initializes DDP resources, initializes offload callbacks, creates HBAs, and records any private IPv4 address from each netdev.

Endpoint connect flow uses `init_act_open()`: it updates the selected source address, obtains an L2T entry, allocates an ATID, prepares a CPL active-open WR, initializes windows/credits/MSS, sets socket state to active open, and sends `CPL_ACT_OPEN_REQ`. `do_act_establish()` converts ATID to TID, inserts the TID, initializes receive sequence state, marks the cxgbi socket established, sends queued data, and notifies the connection that TX is open. `do_act_open_rpl()` maps active-open failures to errno and may retry `CPL_ERR_CONN_EXIST`.

Transmit flow queues iSCSI PDUs on `csk->write_queue`. `push_tx_frames()` checks connection state and WR credits, computes WRs needed from the fragment count table, prepends `tx_data_wr` when needed, updates send sequence and credit counters, tracks WRs awaiting ACK, and sends through L2T. `do_wr_ack()` returns credits and advances `snd_una`.

Receive flow enters `do_iscsi_hdr()` on `CPL_ISCSI_HDR`. It validates state and coalesced length, parses the trailing DDP status CPL, records PDU length, digest status, data-DDP flags, and TCP sequence state, trims the skb to the PDU area, queues it on `receive_queue`, and calls `cxgbi_conn_pdu_ready()`. Bad state or malformed data aborts the connection.

Close and abort flows use preallocated CPL skbs from `alloc_cpls()`. Close sends `CPL_CLOSE_CON_REQ` through the write queue. Abort purges TX work, sets abort flags/state, sends `CPL_ABORT_REQ`, handles peer abort requests/replies, and releases resources through `release_offload_resources()`.

DDP initialization queries T3 iSCSI parameters, validates pagepod memory limits, computes a tag mask, sets up a pagepod manager, optionally updates firmware parameters, and installs cdev DDP callbacks. Per-task DDP map/clear writes pagepod memory with ULP memory I/O WRs.

## Dependencies
- T3 Ethernet/offload headers and APIs: CPL structures, `t3cdev`, `cxgb3_register_client`, TID/ATID management, L2T, `cxgb3_ofld_send`, adapter control calls, and firmware exports.
- Shared `libcxgbi` infrastructure for sockets, HBAs, iSCSI transport methods, PDU helpers, DDP pagepod management, and debug/logging macros.
- Linux SCSI, libiscsi, networking skb, timers, dst, and module APIs.

## Integration Points
- Registers with the T3 driver as a client and receives adapter lifecycle callbacks.
- Registers an iSCSI transport and SCSI host template through shared cxgbi helpers.
- Uses netdev private Chelsio port data to preserve/set an iSCSI IPv4 address.
- The shared `cxgbi_device` callback table is filled with T3-specific implementations for active open, close, abort, TX push, RX credits, CPL allocation, and DDP operations.

## Risks
- Connection state handling is race-sensitive: CPL callbacks, timers, and upper-layer close/abort requests share `csk->lock` and socket reference counts.
- `abort_status_to_errno()` accepts `need_rst` but does not write it, suggesting either dead API surface or missing reset-status behavior.
- `do_abort_req()` initializes `rst_status` before calling `abort_status_to_errno()`, so the unused pointer currently has no effect but could mislead future changes.
- DDP pagepod programming sends one WR per pod and can partially fail on allocation; map failure cleanup must be handled by upper layers.
- Private IPv4 address writes reach into `netdev_priv()` as `struct port_info`; this is tightly coupled to the T3 netdev layout.
- WR credit calculations depend on `skb_wrs` initialization from adapter WR length; incorrect fragment accounting can stall or overrun offload TX credits.

## Test/Build Signals
- Build requires `CONFIG_SCSI_CXGB3_ISCSI`, T3 Chelsio Ethernet support, `CHELSIO_LIB`, and iSCSI transport attributes.
- Runtime attach signals include `cxgb3i_dev_open()` registering a cdev, successful DDP/offload init, HBA creation, and `cxgb3i_cpl_handlers` receiving active-open completions.
- Connection tests should cover active-open success, TCAM-full/ARP-miss/connection-exists failures, TX credit exhaustion and WR ACK recovery, DDP and non-DDP receive, digest error flags, close, abort races, adapter reset events, and module unload cleanup.
