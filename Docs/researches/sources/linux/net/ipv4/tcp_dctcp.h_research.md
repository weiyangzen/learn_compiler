# Research: sources/linux/net/ipv4/tcp_dctcp.h

## Purpose
`tcp_dctcp.h` provides the small inline receive-side CE state machine used by DCTCP. It controls when ACKs should advertise CWR demand based on whether recently received packets were ECN CE-marked.

## Important APIs/data structures
- `dctcp_ece_ack_cwr(struct sock *sk, u32 ce_state)` sets or clears `TCP_ECN_DEMAND_CWR` in `tcp_sk(sk)->ecn_flags`.
- `dctcp_ece_ack_update(struct sock *sk, enum tcp_ca_event evt, u32 *prior_rcv_nxt, u32 *ce_state)` tracks transitions between non-CE and CE receive states.
- The caller supplies persistent `prior_rcv_nxt` and `ce_state` storage; in `tcp_dctcp.c` these live in `struct dctcp`.

## Control flow
`dctcp_ece_ack_update()` converts `CA_EVENT_ECN_IS_CE` into state 1 and `CA_EVENT_ECN_NO_CE` into state 0. If the state changes, it first sends any pending delayed ACK with the previous CE state when an ACK timer is pending, then requests an immediate ACK with `ICSK_ACK_NOW`. It updates `prior_rcv_nxt`, stores the new CE state, and calls `dctcp_ece_ack_cwr()` so subsequent ACKs carry the current ECE/CWR demand state.

## Dependencies
The header depends on TCP socket accessors, `enum tcp_ca_event`, `TCP_ECN_DEMAND_CWR`, `ICSK_ACK_TIMER`, `ICSK_ACK_NOW`, and `__tcp_send_ack()`. It assumes inclusion from TCP congestion-control code with the necessary TCP headers already available.

## Integration points
`tcp_dctcp.c` calls `dctcp_ece_ack_update()` from its `.cwnd_event` callback on `CA_EVENT_ECN_IS_CE` and `CA_EVENT_ECN_NO_CE`. This links TCP receive ECN event reporting to DCTCP's ACK feedback semantics without exporting a separate symbol.

## Risks
The state machine is intentionally minimal, so it relies on callers to maintain `prior_rcv_nxt` and `ce_state` correctly per socket. Incorrect event ordering or stale state would cause ACKs to advertise the wrong CE transition. Because it may call `__tcp_send_ack()` from an event callback, it must only be used where the TCP stack allows immediate ACK generation.

## Test/build signals
Build signals are primarily compile-time: the header must be included in a context where TCP internals are visible. Runtime tests should exercise transitions from non-CE to CE and back, including the case where a delayed ACK timer is pending, and verify that immediate ACKs and `TCP_ECN_DEMAND_CWR` flag updates match DCTCP expectations.
