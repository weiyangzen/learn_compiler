# Research: sources/linux/net/ipv4/tcp_dctcp.c

## Purpose
`tcp_dctcp.c` implements Data Center TCP. DCTCP uses ECN mark feedback to estimate the fraction of marked packets per RTT, reduces cwnd proportionally to that estimate, and otherwise uses Reno-style additive increase. It targets low-latency, high-throughput datacenter networks with shallow-buffered switches.

## Important APIs/data structures
- `struct dctcp` stores delivered and ECN-marked counters, receive CE state, EWMA `dctcp_alpha`, next RTT boundary, loss undo cwnd, and `struct tcp_plb_state`.
- `DCTCP_MAX_ALPHA` is 1024, matching the fixed-point alpha range.
- Module parameters `dctcp_shift_g` and `dctcp_alpha_on_init` tune EWMA gain and initial alpha. `dctcp_shift_g` is constrained to 0..10 by a custom parameter setter.
- `dctcp` is the real ECN-requiring congestion-control ops table named `"dctcp"`.
- `dctcp_reno` is an internal fallback ops table used when a non-listening/non-closed socket lacks ECN support.
- BTF kfunc registration exposes selected DCTCP callbacks to BPF struct-ops.

## Control flow
`dctcp_init()` allows operation when ECN is active or the socket is listening/closed; otherwise it switches the socket to `dctcp_reno` and disables ECT transmission. During ACK processing, `dctcp_update_alpha()` checks whether the current RTT epoch has ended, computes delivered and CE-delivered deltas, updates PLB state, applies EWMA decay, adds the marked fraction, publishes `dctcp_alpha`, and resets epoch counters. `dctcp_ssthresh()` records the loss cwnd and returns `cwnd - cwnd * alpha / 2048`, with a minimum of 2. `dctcp_cwnd_event()` updates the CE ACK state machine for ECN events and reacts to loss. `dctcp_state()` handles recovery entry, while `dctcp_cwnd_undo()` restores the larger of current cwnd and recorded loss cwnd. `dctcp_get_info()` fills inet_diag DCTCP information.

## Dependencies
The implementation depends on `<net/tcp.h>`, inet_diag definitions, BTF/kfunc APIs, `tcp_dctcp.h` for the CE ACK state machine, Reno helpers, ECN mode helpers, and TCP PLB helpers. It also relies on TCP delivery counters `delivered` and `delivered_ce`.

## Integration points
DCTCP registers as a pluggable congestion-control algorithm through `tcp_cong.c` and marks `.flags = TCP_CONG_NEEDS_ECN`, causing TCP selection logic to negotiate ECN. Diagnostic users can request `INET_DIAG_DCTCPINFO`. PLB integration can trigger flow rehash decisions based on instantaneous ECN marking ratio and retransmission events.

## Risks
Correctness depends on ECN negotiation and CE accounting; without ECN the implementation intentionally falls back to a private Reno ops table. Alpha arithmetic must avoid overflow when shifting delivered CE counts, especially with small `dctcp_shift_g`. The fallback assignment mutates `icsk_ca_ops` inside `.init`, so callers must tolerate an algorithm change during initialization.

## Test/build signals
Build coverage should include `CONFIG_TCP_CONG_DCTCP`, BTF, and inet_diag. Runtime tests should verify ECN-required selection, fallback to `dctcp-reno` when ECN is unavailable, alpha updates from CE-marked traffic, loss/RTO reactions, PLB state updates, and `ss -ti` or inet_diag DCTCP info export.
