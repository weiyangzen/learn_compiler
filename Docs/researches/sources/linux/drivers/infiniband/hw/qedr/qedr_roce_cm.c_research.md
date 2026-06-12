# Research: sources/linux/drivers/infiniband/hw/qedr/qedr_roce_cm.c

## Purpose
`qedr_roce_cm.c` implements the special RoCE GSI QP path over QED LL2. It creates/destroys the GSI QP transport, posts and completes management send/receive work requests, builds RoCE v1/v2 UD headers, and returns synthetic work completions for GSI CQs.

## Important APIs/Data Structures
- Public GSI functions: `qedr_create_gsi_qp`, `qedr_destroy_gsi_qp`, `qedr_gsi_post_send`, `qedr_gsi_post_recv`, `qedr_gsi_poll_cq`, `qedr_store_gsi_qp_cq`, and `qedr_inc_sw_gsi_cons`.
- LL2 callback helpers: `qedr_ll2_complete_tx_packet`, `qedr_ll2_complete_rx_packet`, and `qedr_ll2_release_rx_packet`.
- LL2 lifecycle helpers: `qedr_ll2_start`, `qedr_ll2_stop`, and `qedr_ll2_post_tx`.
- Header construction helpers: `qedr_gsi_build_header` and `qedr_gsi_build_packet` using `struct ib_ud_header` and `struct qed_roce_ll2_packet`.
- Key state lives in `struct qedr_dev` GSI fields and `struct qedr_qp` SQ/RQ shadow arrays.

## Control Flow
- GSI QP creation validates WR/SGE limits, starts an LL2 RoCE connection with RX/TX callbacks, assigns QP number 1, allocates SQ/RQ WR shadow arrays, stores GSI CQs/QP in `dev`, records the LL2 MAC address, destroys the normal firmware CQs for this driver-managed GSI CQ path, and marks the receive CQ as `QEDR_CQ_TYPE_GSI`.
- Send posting requires RTS state, one SEND WR at a time, and SQ SGE limits. It builds an Ethernet/VLAN/GRH-or-IP/UDP/BTH/DETH header, DMA-allocates the packed header, points payload fragments at user SGEs, submits the packet through LL2, stores the WR ID, advances SQ producer, and reports bad WRs on failure.
- Receive posting requires RTR or RTS state, validates one receive SGE, posts the buffer to LL2, records WR ID and SGE in the RQ shadow, and advances RQ producer.
- LL2 TX completion frees the DMA header packet, advances `sq.gsi_cons`, and invokes the send CQ completion handler. LL2 RX completion records status, VLAN, byte length, source MAC, advances `rq.gsi_cons`, and invokes the receive CQ completion handler.
- GSI CQ polling first drains receive completions then send completions from software counters, fills `ib_wc` fields, annotates GRH/IP checksum/SMAC/VLAN metadata, and advances normal software consumers.

## Dependencies
- Depends on RDMA core verbs, user verbs, umem, address/cache helpers, IP/IPv6/UDP headers, CRC/DMA/IOMMU helpers, QED LL2 and RDMA operations, `qedr.h`, `verbs.h`, `qedr_roce_cm.h`, and `rdma/qedr-abi.h`.
- Uses RDMA address/GID helpers such as `rdma_read_gid_l2_fields`, `rdma_ah_read_grh`, `ib_ud_header_init`, and `ib_ud_header_pack`.
- Uses QED LL2 APIs for acquire, establish, terminate, release, MAC filter, TX packet preparation, TX fragments, and RX buffer posting.

## Integration Points
- Called by the general QP/CQ verbs implementation when an `IB_QPT_GSI` QP is created or when GSI post/poll callbacks are needed.
- Shares GSI state with `main.c`, especially MAC filter updates on netdev address change.
- Provides management datagram handling for RoCE because the GSI CQ is driver-managed rather than firmware-CQ based.
- Uses `struct qedr_ah` address handles created by the general verbs layer to obtain DMAC and GRH/GID attributes.

## Risks
- GSI queue state is maintained in software counters separate from normal hardware CQE flow; counter desynchronization can drop or duplicate completions.
- `qedr_gsi_post_send` checks `wr->next` after submitting the first WR, so callers passing a chain can partially transmit before receiving an error for the second WR.
- TX payload fragment failures after the header is posted cannot free all resources immediately and rely on completion cleanup.
- Header construction depends on correct GID type, VLAN, IPv4-mapped GID detection, PSN incrementing, and device MAC state.
- RX completion writes source MAC through casts into byte arrays; alignment and endian assumptions should be treated carefully.

## Test/Build Signals
- RoCE GSI tests should create/destroy QP1, post receive buffers, send MAD/UD traffic over RoCE v1, RoCE v2 IPv4, and RoCE v2 IPv6, and poll both send and receive completions.
- VLAN and loopback cases should verify WC flags, VLAN ID/SL, SMAC, GRH, checksum flags, and `QED_LL2_TX_DEST_LB` selection.
- Failure tests should cover LL2 acquire/establish/filter errors, TX header failure, RX buffer posting failure, and QP state validation.
- Build with qedr enabled to validate LL2 callback signatures and RDMA header helper APIs.
