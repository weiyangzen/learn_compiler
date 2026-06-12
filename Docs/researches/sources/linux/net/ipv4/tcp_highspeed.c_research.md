# Research: sources/linux/net/ipv4/tcp_highspeed.c

## Purpose
`tcp_highspeed.c` implements Sally Floyd's HighSpeed TCP from RFC 3649. It increases aggressiveness at large congestion windows by using a table-driven additive-increase and multiplicative-decrease schedule while retaining slow-start behavior from the TCP core.

## Important APIs/data structures
- `hstcp_aimd_vals[]` is the RFC-derived cwnd-to-multiplicative-decrease table. `md` is fixed point scaled by 256.
- `struct hstcp` stores `ai`, the current index into the AIMD table.
- `hstcp_init()` clamps `snd_cwnd_clamp` to keep later fixed-point decrease arithmetic safe.
- `hstcp_cong_avoid()` updates the table index and performs additive increase.
- `hstcp_ssthresh()` applies table-driven multiplicative decrease.
- `tcp_highspeed` registers congestion-control name `"highspeed"`.

## Control flow
On initialization, the per-flow table index is reset and the congestion-window clamp is capped. During congestion avoidance, the algorithm requires a cwnd-limited flow. Slow start delegates to `tcp_slow_start()`. Outside slow start, it advances or retreats `ca->ai` until the current cwnd falls into the table interval, then increments `snd_cwnd_cnt` by `ai + 1` and raises cwnd by one when the counter crosses the current cwnd. On loss, `hstcp_ssthresh()` subtracts `cwnd * md / 256` from the current cwnd with a floor of 2.

## Dependencies
The file depends on `<net/tcp.h>` for TCP state, cwnd helpers, Reno undo, slow start, and registration APIs. It uses module initialization and metadata APIs but has no dynamic allocation or external subsystem dependency beyond the congestion-control registry.

## Integration points
HighSpeed TCP is a standard `struct tcp_congestion_ops` provider registered through `tcp_cong.c`. TCP invokes its `.init`, `.ssthresh`, `.undo_cwnd`, and `.cong_avoid` callbacks through `icsk_ca_ops`.

## Risks
The AIMD table is central to correctness; incorrect table values or index movement would violate RFC 3649 behavior. Slow-start code ignores the returned leftover ACK count from `tcp_slow_start()`, so post-slow-start handling follows the existing implementation's simpler pattern rather than immediately applying congestion avoidance to remaining ACKs. The clamp adjustment is important to avoid overflow in decrease arithmetic.

## Test/build signals
Build coverage should include `CONFIG_TCP_CONG_HIGHSPEED` and the `BUILD_BUG_ON(sizeof(struct hstcp) > ICSK_CA_PRIV_SIZE)` check. Runtime tests should verify module registration as `highspeed`, table index movement as cwnd crosses thresholds, additive growth above Reno at high cwnd, loss backoff from the matching table entry, and clean module unload.
