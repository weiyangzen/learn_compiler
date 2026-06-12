# Research: sources/linux/drivers/scsi/cxgbi/libcxgbi.h

## Purpose

`libcxgbi.h` defines the shared contract for Chelsio iSCSI offload drivers. It exposes debug flags, protocol sizing constants, SKB control-block helpers, cxgbi socket/device/session/task data structures, callback hooks that adapter drivers must fill, and exported function prototypes implemented by `libcxgbi.c`.

The header is the boundary between common libiscsi integration and hardware-specific drivers such as `cxgb4i.c`. It keeps Chelsio TCP offload, DDP, and iSCSI PDU metadata in common forms so multiple adapter generations can share most transport logic.

## Important APIs and Data Structures

Debug support is controlled by `enum cxgbi_dbg_flag`, `log_debug`, and `pr_info_ipaddr`. Protocol sizing macros include `CXGBI_MAX_CONN`, `SKB_TX_ISCSI_PDU_HEADER_MAX`, `ISCSI_PDU_NONPAYLOAD_LEN`, `ULP2_MODE_ISCSI`, `ULP2_MAX_PKT_SIZE`, `ULP2_MAX_PDU_PAYLOAD`, `CXGBI_ULP2_MAX_ISO_PAYLOAD`, and `CXGBI_MAX_ISO_DATA_IN_SKB`.

`struct sge_opaque_hdr` models reserved TX headroom used by the Chelsio SGE. `struct cxgbi_sock` is the central offloaded TCP/iSCSI connection object. It stores the owning `cxgbi_device`, hardware TID/ATID, state/flags, MTU/MSS/queue/channel fields, L2T pointer, preallocated CPL SKBs, RX/TX queues, retry timer, completion, callback linkage to libiscsi, TCP sequence/window accounting, digest lengths, and ISO fallback state.

`enum cxgbi_sock_states` and `enum cxgbi_sock_flags` define connection lifecycle and event flags. State values cover closed, connecting, active open, established, active/passive close, close wait, and aborting. Flags track abort replies, abort requests, sent TX data, active close need, ATID/TID ownership, offload-down, and logout response.

SKB metadata is defined by `struct cxgbi_skb_cb`, `struct cxgbi_skb_rx_cb`, `struct cxgbi_skb_tx_cb`, `enum cxgbi_skcb_flags`, and helper macros such as `CXGBI_SKB_CB`, `cxgbi_skcb_tcp_seq`, `cxgbi_skcb_rx_pdulen`, `cxgbi_skcb_tx_wr_next`, and `cxgbi_skcb_tx_ulp_mode`. Inline helpers set, clear, and test SKB and socket flags.

Device and transport structures include `struct cxgbi_hba`, `struct cxgbi_ports_map`, `struct cxgbi_device`, `struct cxgbi_conn`, `struct cxgbi_endpoint`, `struct cxgbi_task_data`, and `struct cxgbi_iso_info`. `struct cxgbi_device` contains adapter identity, ports, HBAs, PCI device, iscsi transport, PPM/DDP callbacks, socket/offload callbacks, TX/RX sizing, queue selection, and driver-private `dd_data`.

The prototype section exports device registration, HBA management, port-map management, socket state helpers, connection PDU functions, task cleanup, parameter accessors, endpoint/session/connection methods, DDP helpers, iSCSI transport registration helpers, and attribute visibility.

## Control Flow

This header has no standalone runtime control flow, but its inline helpers participate directly in the driver flow. Socket flag and state helpers update `cxgbi_sock` while emitting debug logs. Reference helpers wrap `kref_get` and `kref_put`, with `cxgbi_sock_free` freeing sockets after the final reference.

Write-request queue helpers maintain the linked list of in-flight SKBs awaiting firmware credits. `cxgbi_sock_enqueue_wr` takes an extra SKB reference, chains the SKB through the tx control-block `wr_next` field, and appends it to `wr_pending_tail`. `cxgbi_sock_dequeue_wr`, `cxgbi_sock_peek_wr`, and `cxgbi_sock_count_pending_wrs` are used by ACK handling to release credited work requests and verify credit invariants.

`alloc_wr` is a small helper for allocating and zeroing SKBs that carry Chelsio work requests. It reserves the requested work-request length by advancing SKB tail and reports OOM through kernel logging.

The exported prototypes describe the expected call graph: adapter drivers register devices and install `cxgbi_device` callbacks; libiscsi transport callbacks call common endpoint/session/PDU APIs; adapter CPL handlers call common socket and PDU-ready APIs; common transmit and DDP code calls back into adapter-specific work-request functions.

## Dependencies

The header depends on kernel core, debugfs, list, netdevice, VLAN, scatterlist, SKB, vmalloc, SCSI device, and `libiscsi_tcp` headers. It also depends on `libcxgb_ppm.h` for page-pod manager types such as `struct cxgbi_ppm`, `struct cxgbi_task_tag_info`, `struct cxgbi_pagepod`, and tag-format helpers.

It assumes `dbg_level` exists in the including C file because `log_debug` references that symbol. Both `libcxgbi.c` and `cxgb4i.c` define a file-local `dbg_level` before including the header.

It stores `struct cxgbi_skb_cb` inside `sk_buff::cb`, so any change to the control-block structure must remain within kernel SKB CB size. `libcxgbi.c` enforces this with a module-init build/runtime assertion.

## Integration Points

The strongest integration point is `struct cxgbi_device`. Adapter drivers allocate it through `cxgbi_device_register`, fill hardware fields and callbacks, and store adapter low-level data in `dd_data`. Common code later treats those callbacks as mandatory operations for active open, close, abort, TX pushing, RX credit return, DDP setup, and resource release.

`struct cxgbi_sock` integrates adapter CPL handlers, common socket state, libiscsi connection callbacks, and net routing resources. The `user_data` field links to `struct iscsi_conn`, protected by `callback_lock`, and the address unions support IPv4 and IPv6 endpoint paths.

`struct cxgbi_task_data` is appended after `struct iscsi_tcp_task` in libiscsi task private storage. It lets common PDU code carry SKB, scatterlist, fragment, DDP tag, data length, and ISO state across `alloc_pdu`, `init_pdu`, `xmit_pdu`, and cleanup callbacks.

SKB control-block flags are the protocol handoff between adapter receive handlers and common receive delivery. Adapter code sets `SKCBF_RX_HDR`, `SKCBF_RX_DATA`, `SKCBF_RX_STATUS`, `SKCBF_RX_DATA_DDPD`, digest-error flags, and `pdulen`; common code consumes them in `cxgbi_conn_pdu_ready`.

## Risks

Because this header defines shared layout, structure changes have cross-file ABI-like consequences within the driver. Reordering fields is usually safe only with a full rebuild, but changing semantics of callback fields, SKB CB fields, or task-private layout can break adapter/common coordination.

The macros assume `dbg_level` is in scope and that callers pass SKBs whose `cb` storage is owned by cxgbi. Reusing these helpers on SKBs shared with another subsystem control-block format would corrupt metadata.

`struct cxgbi_sock` is concurrency-heavy. Fields are protected by a mix of spinlocks, rwlocks, completions, timers, krefs, SKB queues, and external adapter TID tables. The header exposes many inline mutations, so callers must already hold the correct lock where required.

`cxgbi_sock_enqueue_wr` intentionally takes an extra SKB reference because both driver and queue accounting own the packet. Any caller that bypasses the matching dequeue/free helpers risks leaks or premature frees.

The DDP and ISO constants encode firmware limits. Raising payload or fragment limits without matching adapter capabilities can create work requests the hardware cannot process.

## Test and Build Signals

Build signals include successful compilation of both `libcxgbi.c` and adapter drivers with the same declarations, no missing `dbg_level` symbol at include sites, and `BUILD_BUG_ON` confirming `struct cxgbi_skb_cb` fits in `sk_buff::cb`.

Static review should confirm every callback in `struct cxgbi_device` used by common code is initialized by the adapter before endpoint operations are possible. It should also confirm `iscsi_task_cxgbi_data` matches the task private allocation size used during session creation.

Runtime signals are indirect: stable connect/disconnect cycles without cxgbi socket leaks, WR credit invariant logs staying quiet, SKB receive flags producing valid PDU delivery, DDP tags parsing back into task index/session age, and unload paths releasing all devices and sockets without use-after-free warnings.
