# Research: sources/linux/drivers/infiniband/sw/rxe/rxe_recv.c

## Purpose
`rxe_recv.c` is the RXE packet ingress validator and dispatcher. It receives SKBs from the UDP tunnel or loopback path, validates destination GID, BTH opcode, packet length, QP type/state, addressing, pkey/qkey, and ICRC, then routes packets to the responder, completer, or multicast fanout.

## Important APIs/Data Structures
- `rxe_rcv()` is the main receive entry point.
- `hdr_check()` resolves the destination QP and performs QP-level validation.
- `rxe_rcv_pkt()` dispatches request packets to `rxe_resp_queue_pkt()` and ack/response packets to `rxe_comp_queue_pkt()`.
- `rxe_rcv_mcast_pkt()` clones multicast packets across attached QPs.
- `rxe_chk_dgid()` verifies destination IP/GID against multicast or the RDMA GID table.

## Control Flow
Receive starts with minimal packet-length and DGID checks. The BTH opcode indexes `rxe_opcode[]`; unknown or zero-length opcode entries are rejected before header length math. Header validation finds a QP by QPN or GSI index, checks QP type and state, validates RC/UC source and destination addresses against the primary AV, and checks pkey/qkey. After ICRC verification, unicast packets are queued to the QP; multicast packets are delivered to each member QP with cloned SKBs as needed.

## Dependencies
The file depends on RXE opcode tables, header accessors, multicast group helpers, QP pools, RDMA GID lookup, VLAN/IP helpers, SKB cloning, and responder/completer queue functions.

## Integration Points
`rxe_net.c` hands UDP and loopback packets here. The responder path in `rxe_resp.c` and completer path outside this subset consume queued SKBs. Multicast integration relies on RXE multicast group state embedded in `struct rxe_dev`.

## Risks
Packet validation is security-sensitive because network input is untrusted. Refcounts on QPs and the IB device must be balanced on all drop and multicast clone paths. The unknown-opcode guard prevents an underflow in ICRC header handling; removing or weakening it risks out-of-bounds reads.

## Test/Build Signals
Tests should inject malformed BTH opcodes, short packets, bad ICRC, wrong pkey/qkey, wrong RC address tuple, multicast packets with multiple QPs, VLAN receive, and loopback traffic. Counters such as `RXE_CNT_RCVD_PKTS`, bad pkey, and qkey violation counters are useful runtime signals.
