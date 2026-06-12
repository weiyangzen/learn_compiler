# Research: sources/linux/drivers/net/ethernet/qlogic/qed/qed_iwarp.c

## Purpose
`qed_iwarp.c` implements the QED core iWARP transport for RDMA over TCP. It owns iWARP-specific device capability initialization, QP creation/modification/destruction, TCP and MPA offload ramrods, passive listener handling, active connection setup, LL2 packet steering for SYN/OOO/unaligned MPA traffic, and firmware asynchronous event dispatch back to the RDMA upper layer.

## Important APIs/Data Structures
- Public iWARP entry points include `qed_iwarp_init_devinfo`, `qed_iwarp_init_hw`, `qed_iwarp_init_fw_ramrod`, `qed_iwarp_alloc`, `qed_iwarp_setup`, `qed_iwarp_stop`, `qed_iwarp_resc_free`, `qed_iwarp_create_qp`, `qed_iwarp_modify_qp`, `qed_iwarp_destroy_qp`, `qed_iwarp_fw_destroy`, `qed_iwarp_query_qp`, `qed_iwarp_connect`, `qed_iwarp_accept`, `qed_iwarp_reject`, `qed_iwarp_create_listen`, `qed_iwarp_destroy_listen`, and `qed_iwarp_send_rtr`.
- Endpoint/QP state is carried by `struct qed_iwarp_ep`, `struct qed_rdma_qp`, `enum qed_iwarp_qp_state`, and `enum qed_iwarp_ep_state`. QP state conversion is handled by `qed_roce2iwarp_state()` and the private `qed_iwarp2roce_state()`.
- CID allocation uses two RDMA bitmaps: `cid_map` for normal iWARP/QP CIDs and `tcp_cid_map` for preallocated passive TCP CIDs. `qed_iwarp_cid_cleaned()` releases IDs on firmware cleanup events.
- MPA private data and async output share per-endpoint coherent memory (`struct qed_iwarp_ep_memory`), including `in_pdata`, `out_pdata`, and the `union async_output` firmware writes.
- LL2 receive and alignment handling uses `struct qed_iwarp_ll2_buff`, `struct qed_iwarp_ll2_mpa_buf`, `struct qed_iwarp_fpdu`, the per-function iWARP lists in `struct qed_iwarp_info`, and helper classifiers for packed, partial, and unaligned FPDUs.
- MPA v2 negotiation is encoded with the local `struct mpa_v2_hdr` and constants for peer-to-peer and RTR capability bits.

## Control Flow
- Device setup starts with capability overrides in `qed_iwarp_init_devinfo()`, PRS TCP search enablement in `qed_iwarp_init_hw()`, bitmap/endpoint preallocation in `qed_iwarp_alloc()`, and runtime setup in `qed_iwarp_setup()`. Setup initializes receive-window parameters, CRC/MPA/RTR defaults, locks/lists, the iWARP async callback, OOO support, and three LL2 connections.
- QP creation allocates one shared coherent page for SQ/RQ PBLs, acquires an iWARP CID, fills `IWARP_RAMROD_CMD_ID_CREATE_QP`, and returns PBL virtual/physical addresses. QP modification validates state transitions under `qp_lock` and sends a firmware modify ramrod for external transitions into closing or error. Destruction forces error state, waits for the endpoint to close, destroys endpoint memory, posts the firmware destroy ramrod, and frees the shared queue.
- Active connect validates ORD/IRD, allocates a QP/TCP CID and endpoint, attaches the endpoint to the QP and active endpoint list, fills addressing/MAC/MSS/private data, optionally prepends MPA v2 negotiation data, and sends TCP offload. On TCP connect success, the async path sends MPA offload; on failure it marks the endpoint closed and notifies the callback.
- Passive connect begins on the SYN LL2 receive callback. The packet is parsed for Ethernet/VLAN/IP/TCP tuple, matched against `listen_list`, screened for duplicate active endpoints, bound to a preallocated endpoint, and offloaded as passive TCP using the original SYN buffer. On TCP connect success, MPA request data is parsed and a `QED_IWARP_EVENT_MPA_REQUEST` is delivered. `qed_iwarp_accept()` attaches a QP and posts MPA offload; `qed_iwarp_reject()` posts MPA offload with the reject flag and no QP.
- MPA completion events update negotiated ORD/IRD, move successful QPs to RTS, set endpoint state to established, and return failures to the callback with errno-style status. Close/error events move QPs to error, mark endpoints closed with release ordering, remove them from active lists, and call endpoint callbacks.
- LL2 MPA processing classifies received MPA fragments as packed, partial, or unaligned. Packed FPDUs are looped back to firmware with header and payload fragments; partial FPDUs are stored in `partial_fpdus`; split FPDUs can be copied through `mpa_intermediate_buf`, recycled through a drop packet, or retried from `mpa_buf_pending_list` when TX resources free.
- Stop tears down preallocated endpoints, waits for TCP and normal CID maps to clear unless recovery is in progress, terminates/releases LL2 handles, and removes the iWARP MAC filter.

## Dependencies
- Depends on QED RDMA core state (`qed_rdma.h`), context/CID management (`qed_cxt.h`), slowpath queue posting (`qed_sp.h`), LL2 connections (`qed_ll2.h`), OOO support (`qed_ooo.h`), hardware register helpers, DMA coherent allocation, spinlocks, lists, TCP/IP/VLAN header parsing, and firmware HSI ramrod/event structures.
- Uses Linux networking headers for Ethernet, VLAN, IPv4, IPv6, and TCP parsing, plus endian conversion helpers for MPA and firmware fields.
- Relies on firmware async event codes such as TCP connect complete, MPA reply/complete, QP in error, CID cleaned, SRQ empty/limit, and CQ overflow.

## Integration Points
- Called by QED RDMA bring-up/tear-down code to initialize iWARP mode, register firmware async callbacks, allocate resources, and start/stop LL2 infrastructure.
- Exposes the core operations consumed by the upper RDMA/qedr layer: connect, listen, accept, reject, send RTR, QP lifecycle, and query state.
- Uses upper-layer `iwarp_event_handler` callbacks stored in endpoints/listeners to report MPA request/reply, active/passive completion, disconnect, close, terminate, CQ/SRQ, and error events.
- Integrates with LL2 by acquiring dedicated SYN, OOO, and MPA connections; packet callbacks bridge raw SYN/unaligned traffic into firmware offload flows.
- Integrates with the QED slowpath queue through `qed_sp_init_request()` and `qed_spq_post()` for iWARP create/modify/destroy QP, TCP offload, MPA offload, and send-RTR ramrods.

## Risks
- Endpoint, QP, and CID lifetime is highly asynchronous. Bugs in list removal, bitmap release, `ep->qp` clearing, or firmware cleanup handling can leak resources or cause use-after-free.
- Passive SYN processing intentionally relies on preallocated TCP CIDs and endpoints because allocation happens in a receive path; depletion of the free endpoint list drops connection attempts.
- `qed_iwarp_destroy_qp()` waits up to 20 seconds for endpoint closure and logs a timeout before destroying endpoint memory, so firmware/event ordering issues can surface as long teardown latency or stale callbacks.
- MPA private data length arithmetic assumes firmware-provided ULP lengths include any MPA v2 header; malformed lengths could underflow if firmware validation changes.
- The unaligned MPA path is complex and resource-sensitive. TX ring backpressure leaves buffers on `mpa_buf_pending_list`, and split packets over more than two segments depend on correct recycle/drop completions.
- Listener and endpoint tuple matching is protected by `iw_lock` only around list mutations; read-side list walks must run in contexts where concurrent deletion is otherwise controlled.
- LL2 stop removes the MAC filter after terminating handles. Partial setup failures rely on `qed_iwarp_ll2_stop()` cleaning any handles that were already acquired.

## Test/Build Signals
- Build with RDMA/iWARP, LL2, OOO, IPv4, and IPv6 enabled to cover all header parsing and firmware ramrod structures used here.
- Exercise active connect, passive listen/accept, reject, MPA v1/v2 private data, zero-send/write/read RTR negotiation, and invalid ORD/IRD paths.
- Stress concurrent QP destroy, TCP reset/FIN, MPA timeout/reject, recovery-in-progress, and CID cleaned events to validate endpoint closure and bitmap draining.
- Run traffic with VLAN, IPv4, IPv6, retransmitted SYNs, unmatched listeners, duplicate tuples, MTU-derived MSS limits, and checksum/error-flagged SYN packets.
- Test OOO and unaligned MPA receive paths with fragmented FPDUs, one-byte MPA length headers, right-edge trim events, TX ring backpressure, and slowpath flush.
- Verify stop/unload after failed LL2 setup and after active traffic to catch leaked LL2 buffers, endpoint memory, and unreleased CIDs.
