# Research: sources/linux/drivers/scsi/cxgbi/cxgb4i/cxgb4i.c

## Purpose

`cxgb4i.c` is the Chelsio T4/T5/T6 iSCSI offload driver. It binds the common cxgbi/libiscsi transport layer to the cxgb4 Ethernet/offload device interface, registers an iSCSI transport named `cxgb4i`, creates SCSI hosts for Chelsio ports, handles Chelsio Protocol Language (CPL) messages, and implements the hardware-specific operations exposed through `struct cxgbi_device`.

The file owns active-open setup, close and abort work requests, transmit work-request construction, receive CPL decoding, DDP page-pod programming, TCB setup for digest/page size, cxgb4 ULD registration, and optional DCB priority handling.

## Important APIs and Data Structures

The external-facing objects are `cxgb4i_uld_info`, `cxgb4i_host_template`, and `cxgb4i_iscsi_transport`. The ULD object plugs into `cxgb4_register_uld`; the host template plugs into SCSI/libiscsi; the transport delegates most session, endpoint, task, and PDU methods to `libcxgbi.c`.

The main hardware callback table is `cxgb4i_cplhandlers`, indexed by CPL opcode. It maps connection and data messages such as `CPL_ACT_ESTABLISH`, `CPL_ACT_OPEN_RPL`, `CPL_FW4_ACK`, `CPL_ISCSI_HDR`, `CPL_ISCSI_DATA`, `CPL_RX_DATA_DDP`, `CPL_RX_ISCSI_CMP`, and abort/close replies to local handlers.

Important functions include `t4_uld_add`, `t4_uld_rx_handler`, `t4_uld_state_change`, `cxgb4i_ofld_init`, `cxgb4i_ddp_init`, `init_act_open`, `send_act_open_req`, `send_act_open_req6`, `push_tx_frames`, `cxgb4i_make_tx_data_wr`, `send_tx_flowc_wr`, `do_rx_iscsi_hdr`, `do_rx_iscsi_data`, `do_rx_data_ddp`, `do_rx_iscsi_cmp`, `do_fw4_ack`, `ddp_set_map`, `ddp_setup_conn_pgidx`, and `ddp_setup_conn_digest`.

Core state is held in common-library objects from `libcxgbi.h`: `struct cxgbi_device`, `struct cxgbi_sock`, SKB control-block flags, DDP tag info, and ISO transmit metadata. This file also uses cxgb4 private objects such as `struct cxgb4_lld_info`, `struct tid_info`, `struct l2t_entry`, `struct adapter`, and `struct port_info`.

Module parameters tune runtime behavior: `dbg_level`, `cxgb4i_rcv_win`, `cxgb4i_snd_win`, `cxgb4i_rx_credit_thres`, `cxgb4i_max_connect`, and `cxgb4i_sport_base`.

## Control Flow

Module initialization registers the libiscsi transport with `cxgbi_iscsi_init`, registers the cxgb4 iSCSI ULD, and optionally registers a DCB notifier. Exit unregisters the notifier, cxgb4 ULD, all T4 cxgbi devices, and the iSCSI transport.

Adapter bring-up starts in `t4_uld_add`. It allocates a `cxgbi_device`, copies cxgb4 low-level info into the private area, fills port, queue, PCI, MTU, transport, window, and SKB-reservation fields, initializes DDP resources, decides whether ISO transmit is available, installs offload callback functions, and adds one SCSI HBA per port through `cxgbi_hbas_add`.

Connection setup is called from the common endpoint path through `csk_init_act_open`. `init_act_open` resolves the neighbor, allocates an ATID, obtains an L2 table entry, optionally registers an IPv6 CLIP entry, chooses queue ids and windows, initializes WR credits, takes a module reference, moves the socket to `CTP_ACTIVE_OPEN`, and sends an IPv4 or IPv6 active-open CPL. `do_act_establish` converts the ATID into a TID, records sequence numbers and advertised MSS, calls `cxgbi_sock_established`, pushes queued TX data if present, and wakes libiscsi transmit. `do_act_open_rpl` handles failure, retrying `CPL_ERR_CONN_EXIST` once through a timer and otherwise failing the cxgbi socket.

Transmit flow starts when `libcxgbi.c` queues an SKB and calls `csk_push_tx_frames`. `push_tx_frames` checks connection state and WR credits, sends the initial `FW_FLOWC_WR` if no data has gone out, computes credits for immediate or scatter-gather offload packets, optionally requests completion, wraps SKBs in `FW_OFLD_TX_DATA_WR` or `FW_ISCSI_TX_DATA_WR`, updates `snd_nxt`, tracks pending work requests, installs an ARP error handler, and submits through `cxgb4_l2t_send`. ISO transmit SKBs get a `CPL_TX_DATA_ISO` header derived from `struct cxgbi_iso_info`.

Receive flow enters `t4_uld_rx_handler`, which converts either inline response data or a packet gather list into an SKB, reads the CPL opcode, and dispatches through `cxgb4i_cplhandlers`. Header/data CPLs validate TIDs and state, trim CPL headers, mark SKB flags, maintain `rcv_nxt`, and queue the SKBs. DDP/completion CPLs record digest/status bits, mark the leading SKB ready, and call `cxgbi_conn_pdu_ready` to feed libiscsi. Unexpected `CPL_RX_DATA` triggers an abort because normal iSCSI receive is expected through iSCSI-specific CPLs.

Close and abort flow is split between this file and the common state machine. This file builds `CPL_CLOSE_CON_REQ`, `CPL_ABORT_REQ`, and `CPL_ABORT_RPL`; common callbacks consume peer close, close reply, and abort reply events. Resource release frees preallocated CPL SKBs, queued TX data, L2T entries, CLIP entries, ATIDs/TIDs, and pending WR references.

DDP setup builds page-pod write work requests. `cxgb4i_ddp_init` validates adapter iSCSI memory, configures tag format and PPM resources, installs DDP callbacks, and sets TX/RX max payload sizes. `ddp_set_map` breaks page-pod writes into ULPTX memory-write chunks. Per-connection TCB setup uses `CPL_SET_TCB_FIELD` and waits for `do_set_tcb_rpl` completion.

## Dependencies

This file depends on Chelsio cxgb4 headers and hardware APIs: `cxgb4.h`, `cxgb4_uld.h`, `t4fw_api.h`, `t4_msg.h`, `t4_regs.h`, `l2t.h`, and `clip_tbl.h`. It also includes `cxgb4i.h` and the common library header `../libcxgbi.h`.

Kernel dependencies include module parameters, SCSI host/libiscsi APIs, TCP routing helpers, netdevice and neighbor APIs, SKB APIs, timers, completions, DMA/scatter-gather helpers through the common layer, and optional DCB notifier APIs under `CONFIG_CHELSIO_T4_DCB`.

Hardware dependencies are Chelsio T4/T5/T6 CPL formats, firmware work requests, TID/ATID tables, L2T entries, ULP memory writes for page pods, adapter MTU tables, queue ids, write-request credit accounting, and firmware version support for ISO transmit.

## Integration Points

The major integration point with `libcxgbi.c` is `struct cxgbi_device`. `cxgb4i_ofld_init` fills function pointers for offload resource release, TX push, abort, close, RX credit return, CPL SKB allocation, and active open. `cxgb4i_ddp_init` fills DDP setup, page-pod map, and PPM lookup functions.

The driver integrates with libiscsi through `cxgb4i_iscsi_transport`, which reuses common cxgbi endpoint/session/connection/PDU methods. It integrates with SCSI through `cxgb4i_host_template`, with cxgb4 through ULD add/RX/state-change callbacks, and with netdevice state through L2T, CLIP, link speed, DCB, and route-selected ports.

Receive handlers hand completed PDUs to `cxgbi_conn_pdu_ready`; TX ack handlers hand WR credits to `cxgbi_sock_rcv_wr_ack`; connection handlers call common state transitions such as `cxgbi_sock_established`, `cxgbi_sock_fail_act_open`, `cxgbi_sock_rcv_peer_close`, `cxgbi_sock_rcv_close_conn_rpl`, and `cxgbi_sock_rcv_abort_rpl`.

## Risks

The TX path is credit-sensitive. `wr_cred`, `wr_una_cred`, `skb->csum` as a stored credit count, and pending WR references must stay consistent or transmit can stall, overrun credits, or leak SKBs. The common invariant check helps but only after acks.

Connection state is shared between interrupt/RX context, timers, endpoint disconnect, and libiscsi callbacks. Most transitions are under `csk->lock`, but active-open retry, abort/close races, and module-reference handling are fragile.

RX PDU assembly relies on `csk->skb_ulp_lhdr` and SKB flags being updated in the correct CPL order. Missing headers, duplicate completions, bad sequence numbers, or mismatched PDU lengths lead to aborts. Changes to CPL formats or chip-version branches can silently break receive parsing.

DDP and digest setup wait synchronously for TCB replies. Missing completions, stale `csk->err`, or device-down paths can hang or return misleading status. Page-pod writes also depend on valid DMA mappings and the common PPM allocator.

Hardware-specific branches for T4, T5, and T6 differ in active-open request formats, opt bits, immediate memory-write behavior, and ISO support. New adapter support must audit each branch instead of only changing device IDs.

## Test and Build Signals

Build signals include successful compilation with cxgb4 and libcxgbi headers, no missing CPL structure fields, valid `struct iscsi_transport` callbacks, valid `scsi_host_template` fields, and clean optional builds with and without IPv6 and `CONFIG_CHELSIO_T4_DCB`.

Probe smoke signals are module version logging, successful `cxgbi_iscsi_init`, ULD registration, `t4_uld_add` logging adapter/queue/port information, successful DDP setup, offload initialization, and one HBA registered per port.

Runtime signals include successful active-open to an iSCSI target, `CPL_ACT_ESTABLISH` producing an established socket, TX work requests receiving `CPL_FW4_ACK` credits, RX iSCSI header/data/DDP completions reaching `cxgbi_conn_pdu_ready`, and clean logout/close without abort fallback.

Regression coverage should include IPv4 and IPv6 login, header and data digest combinations, DDP and non-DDP reads, data-out writes with and without ISO transmit, connection refusal/timeout/ARP miss, adapter detach, DCB priority change when enabled, and unload after active connections.
