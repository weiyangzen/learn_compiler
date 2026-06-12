# Research: sources/linux/drivers/infiniband/hw/hfi1/ud.c

## Purpose

`ud.c` implements HFI1 Unreliable Datagram transmit and receive handling, including 9B and 16B packet header construction, local loopback delivery, P_Key and Q_Key validation, management packet special cases, congestion notification packet (CNP) responses, and receive completion generation for UD/GSI/SMI QPs.

## Important APIs/Data Structures

- `hfi1_make_ud_req()` is the public UD send constructor.
- `hfi1_make_ud_req_9B()` and `hfi1_make_ud_req_16B()` construct packet headers for the selected wire format.
- `ud_loopback()` delivers locally addressed sends without going to hardware.
- `hfi1_make_bth_deth()` fills BTH/DETH and immediate-data fields.
- `hfi1_lookup_pkey_idx()` maps received management P_Keys to table indices.
- `return_cnp()` and `return_cnp_16B()` send congestion notification packets.
- `opa_smp_check()` enforces additional OPA SMP rules.
- `hfi1_ud_rcv()` validates and completes inbound UD packets.

## Control Flow

`hfi1_make_ud_req()` obtains a transmit request, handles QP flush states, fetches the next WQE, selects 9B or 16B based on destination LID/address-handle state, and detects local loopback for unicast or permissive GSI destinations. Loopback temporarily drops the send lock, validates destination QP type, P_Key, and Q_Key, copies an optional GRH plus payload into the receive SGE, posts a receive CQE, and then completes the send WQE.

For wire sends, `hfi1_make_ud_req()` initializes SGE state, static rate, send context, SDMA engine, and clears AHG state. The 9B builder computes LRH, GRH, P_Key, padding, SC, DLID/SLID, and BTH/DETH. The 16B builder distinguishes management packets for QP0/QP1 from normal IB-local/global 16B packets, handles multicast GRH conversion, computes flit length and 16B padding, and emits an OPA header.

`hfi1_ud_rcv()` decodes pkey/l4/permissive LID state from 9B or bypass 16B packets, validates length, P_Key, Q_Key, management packet size, SC15/SMP rules, and opcodes. It then gets a receive WQE, enforces posted-buffer length, inserts or synthesizes the GRH expected by verbs consumers, copies payload, and posts `IB_WC_RECV`.

## Dependencies

The file includes Linux networking/MAD headers plus `hfi.h`, `mad.h`, `verbs_txreq.h`, `trace_ibhdrs.h`, and `qp.h`. It depends on RDMA address-handle helpers, RDMAVT QP/WQE/CQ helpers, HFI1 OPA/IB header helpers, P_Key ingress/egress helpers, send-context PIO allocation, CNP/ECN handling, and service-channel mappings.

## Integration Points

`verbs.c` dispatches UD receive opcodes to `hfi1_ud_rcv()` and calls `hfi1_verbs_send()` after `hfi1_make_ud_req()` builds a packet. MAD handling depends on GSI/SMI management packet behavior here. Congestion handling integrates through `return_cnp*()` and `hfi1_cnp_rcv()`. Loopback integrates with the same receive QP and completion machinery used by hardware receives.

## Risks

Important risks include mismatched 9B/16B length and padding accounting, incorrect GRH synthesis for 16B extended LID cases, P_Key/Q_Key exceptions for QP0/QP1, and lock ordering in loopback while receive interrupts can also access QPs. Management packet filtering is subtle because permissive LIDs, SC15, SMP methods, and management P_Keys have special OPA rules. CNP construction bypasses the normal send queue and must allocate PIO buffers safely.

## Test/Build Signals

Runtime coverage should include UD, GSI, and SMI sends/receives; 9B and 16B destinations; multicast with GRH; local loopback; SEND_WITH_IMM; Q_Key mismatch silent drops; bad P_Key accounting; permissive LID rules; SMP size and method checks; and CNP return paths. Build signals include correct prototypes from `verbs.h` and successful compilation against OPA header helpers.
