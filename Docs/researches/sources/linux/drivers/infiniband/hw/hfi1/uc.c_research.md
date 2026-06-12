# Research: sources/linux/drivers/infiniband/hw/hfi1/uc.c

## Purpose

`uc.c` implements HFI1 Unreliable Connected (UC) send-packet construction and receive processing. It handles UC SEND and RDMA WRITE work requests, including segmented transfers across PMTU-sized packets, immediate data, local invalidation/registration work requests, PSN sequencing, receive SGE copying, and completion generation for receives with immediate data.

## Important APIs/Data Structures

- `hfi1_make_uc_req(struct rvt_qp *qp, struct hfi1_pkt_state *ps)` builds the next UC transmit packet from the QP send queue.
- `hfi1_uc_rcv(struct hfi1_packet *packet)` processes an incoming UC packet under the destination QP receive lock.
- `struct hfi1_pkt_state`, `struct verbs_txreq`, `struct rvt_qp`, `struct rvt_swqe`, `struct rvt_sge_state`, `struct ib_other_headers`, and `struct ib_wc` are the central data structures.
- The local `OP(x)` macro maps short opcode names to `IB_OPCODE_UC_*`.
- QP fields such as `s_state`, `s_psn`, `s_len`, `s_cur`, `s_last`, `s_sge`, `s_wqe`, `r_psn`, `r_state`, `r_sge`, `r_rcv_len`, and `s_rdma_read_sge` carry send/receive progress.

## Control Flow

`hfi1_make_uc_req()` first obtains a `verbs_txreq`. If the QP cannot send but is flushable, it flushes the oldest WQE unless SDMA is still pending. For normal sends it chooses 9B or 16B header layout, gets the current WQE, and advances a state machine. New SEND and RDMA WRITE WQEs initialize `s_psn`, `s_sge`, `s_len`, and opcode-specific headers. Large WQEs become FIRST/MIDDLE/LAST packet sequences; small WQEs become ONLY packets. Immediate-data opcodes add the immediate dword and solicited bit as required. The function fills `verbs_txreq` fields and calls `hfi1_make_ruc_header()`.

`hfi1_uc_rcv()` validates common RUC headers, processes ECN, compares incoming PSN with `qp->r_psn`, and uses opcode/state checks to detect sequence errors. Sequence errors rewind or drop current receive state because UC has no retry protocol. SEND packets consume receive WQEs, copy payload into SGEs, and post `IB_WC_RECV` completions on LAST/ONLY. RDMA WRITE packets validate remote-write access and rkey, copy into the target memory region, and only generate a receive completion for WRITE_WITH_IMM. Drop paths increment packet drop counters; local QP operation errors call `rvt_rc_error()`.

## Dependencies

The file includes `hfi.h`, `verbs_txreq.h`, and `qp.h`. It depends on RVT QP state flags (`ib_rvt_state_ops`), RDMAVT send/receive helpers (`rvt_get_swqe_ptr`, `rvt_send_complete`, `rvt_get_rwqe`, `rvt_copy_sge`, `rvt_rkey_ok`, `rvt_recv_cq`), HFI1 header helpers (`hfi1_make_ruc_header`, `hfi1_ruc_check_hdr`), ECN handling, AHG clearing, and SDMA wait state from `iowait`.

## Integration Points

The send engine calls `hfi1_make_uc_req()` through the QP-type make-request dispatch and later passes the produced `verbs_txreq` to `hfi1_verbs_send()`. The receive dispatcher in `verbs.c` calls `hfi1_uc_rcv()` for UC opcodes after QP lookup and basic packet validation. UC reuses the common RUC header and QP infrastructure shared with RC paths, but intentionally lacks RC-style ACK/retry behavior.

## Risks

The major correctness risks are PSN/state-machine drift, SGE rewind handling after malformed segmented SENDs, exact packet-length validation for 9B versus 16B padding, and balancing MR references when receive state is rewound or completed. The transmit path must release `verbs_txreq` on every bail path and avoid flushing WQEs while SDMA descriptors are outstanding. RDMA WRITE receive processing must reject invalid rkeys and access flags without generating completions that imply success.

## Test/Build Signals

Build signals are successful linkage against UC prototypes in `verbs.h`. Runtime validation requires UC SEND, SEND_WITH_IMM, RDMA_WRITE, RDMA_WRITE_WITH_IMM, multi-packet PMTU segmentation, zero-length and invalid-length handling, QP error flushing, and receive queue exhaustion tests. Useful signals include correct CQEs, increasing packet-drop counters on malformed packets, and absence of leaked or stuck `RVT_S_BUSY`/wait flags.
