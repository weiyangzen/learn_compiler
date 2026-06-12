# Research: sources/linux/drivers/infiniband/ulp/ipoib/ipoib_cm.c

## Purpose
`ipoib_cm.c` implements optional IPoIB connected mode over reliable-connected QPs. It handles CM listener setup, passive RX connection acceptance, active TX connection establishment, SRQ and non-SRQ receive buffer management, CM send/receive completions, MTU-too-large feedback, stale connection reaping, and the sysfs `mode` attribute used to switch between datagram and connected modes.

## Important APIs and Data Structures
Key exported functions are `ipoib_cm_dev_init()`, `ipoib_cm_dev_open()`, `ipoib_cm_dev_stop()`, `ipoib_cm_dev_cleanup()`, `ipoib_cm_create_tx()`, `ipoib_cm_destroy_tx()`, `ipoib_cm_send()`, `ipoib_cm_handle_rx_wc()`, `ipoib_cm_handle_tx_wc()`, `ipoib_cm_skb_too_long()`, and `ipoib_cm_add_mode_attr()`. `ipoib_max_conn_qp` limits non-SRQ passive QPs. `struct ipoib_cm_data` carries the UD QPN and CM MTU in private CM data. RX state is tracked through `IPOIB_CM_RX_LIVE`, `IPOIB_CM_RX_ERROR`, and `IPOIB_CM_RX_FLUSH`; TX state uses `IPOIB_FLAG_INITIALIZED` and `IPOIB_FLAG_OPER_UP` in each `ipoib_cm_tx`.

The file uses shared receive queues when available (`priv->cm.srq`, `srq_ring`) and falls back to per-connection `rx_ring` buffers otherwise. RX and TX connection lists (`passive_ids`, `rx_error_list`, `rx_flush_list`, `rx_drain_list`, `rx_reap_list`, `start_list`, `reap_list`) drive asynchronous cleanup.

## Control Flow
Initialization sets up CM work items, queues, optional SRQ storage, receive WR templates, and advertises RC support in the device address. Opening creates a CM ID and listens on `IPOIB_CM_IETF_ID | priv->qp->qp_num`. On incoming `IB_CM_REQ_RECEIVED`, the RX handler allocates an `ipoib_cm_rx`, creates and modifies a QP through INIT/RTR/RTS, optionally preposts non-SRQ receives, moves it to the passive list, and sends a REP.

For active sends, `ipoib_cm_create_tx()` links a new `ipoib_cm_tx` to a neighbor and queues `ipoib_cm_tx_start()`. That worker looks up the already-resolved path, creates a TX QP/CM ID, moves the QP to INIT, and sends a REQ. `IB_CM_REP_RECEIVED` moves the QP to RTR/RTS, marks the connection up, drains queued neighbor packets back through `dev_queue_xmit()`, and sends RTU. Send completions free ring entries and wake the net queue; error completions detach the neighbor and move the TX object to reap work.

Receive completions handle copybreak, page-frag sizing, DMA unmap/remap, pseudo-header reconstruction, stats, and delivery through `netif_receive_skb()`. Stop and stale paths move passive QPs to error, wait for last-WQE/drain completions, and reap CM IDs/QPs.

## Dependencies
This file depends on RDMA CM and verbs APIs (`ib_create_cm_id`, `ib_cm_listen`, `ib_send_cm_req`, `ib_send_cm_rep`, `ib_modify_qp`, SRQ/QP operations), Linux skb/page/DMA helpers, ICMP/ICMPv6 PMTU feedback, and the shared IPOIB path, neighbor, DMA mapping, and NAPI/CQ drain functions declared in `ipoib.h`.

## Integration Points
`ipoib_verbs.c` calls `ipoib_cm_dev_init()` while sizing CQs and may include CM receive capacity. `ipoib_ib.c` dispatches CM completions from shared CQs and uses `ipoib_cm_skb_too_long()` for PMTU feedback. `ipoib_main.c` creates TX CM connections after path resolution and exposes mode switching through `ipoib_set_mode()`. `ipoib_vlan.c` adds the CM mode sysfs file for legacy children.

## Risks
The highest risks are QP teardown ordering, shared CQ accounting, and neighbor ownership. RX QPs attached to an SRQ must be put through error and drained before destruction; timeout paths assume wedged hardware and force reaping. Non-SRQ mode is bounded by `ipoib_max_conn_qp`, so connection pressure can reject requests. MTU mismatches drop packets and trigger PMTU messages. Several paths release and reacquire TX and private locks around blocking RDMA operations, so list membership and refcounts must stay consistent.

## Test and Build Signals
Build with `CONFIG_INFINIBAND_IPOIB_CM=y/m` to cover this file and without it to cover stubs in `ipoib.h`. Runtime signals include switching `mode` between `connected` and `datagram`, verifying MTU changes, creating CM neighbors after path resolution, exercising SRQ and non-SRQ hardware, observing successful REQ/REP/RTU exchange, and checking that stop/remove drains QPs without RX drain timeout warnings.
