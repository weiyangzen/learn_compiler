# Research: sources/linux/net/ipv4/tcp_cdg.c

## Purpose
`tcp_cdg.c` implements CAIA Delay-Gradient congestion control. CDG estimates congestion from RTT gradient trends, probabilistically backs off before loss, and otherwise delegates base window growth to Reno. It also includes Hybrid Slow Start and heuristics for shadow windows, ineffectual backoff, and non-congestion loss tolerance.

## Important APIs/data structures
- `struct cdg_minmax` stores minimum and maximum RTT or gradient values as either fields or packed `u64`.
- `enum cdg_state` distinguishes unknown, non-full, full, and backoff states.
- `struct cdg` stores current and previous RTT windows, optional gradient ring storage, gradient sums, state, delayed-ACK filter state, shadow window, backoff count, and round markers.
- Module parameters include `window`, `backoff_beta`, `backoff_factor`, `hystart_detect`, `use_ineff`, `use_shadow`, and `use_tolerance`.
- `tcp_cdg` is registered as congestion control name `"cdg"`.

## Control flow
`tcp_cdg_init()` allocates an optional gradient ring when `window > 1`, initializes `rtt_seq`, and seeds `shadow_wnd`. `tcp_cdg_acked()` filters RTT samples, updates per-round min/max, and discounts likely delayed ACK samples. `tcp_cdg_cong_avoid()` invokes CDG HyStart while in slow start, closes an RTT round when `ack` passes `rtt_seq`, computes a gradient from current and previous RTT windows, and may call `tcp_cdg_backoff()` when the gradient is positive. If no backoff occurs, Reno growth is applied and shadow window state is advanced. `tcp_cdg_ssthresh()` chooses the decrease behavior based on CDG state, optional tolerance, and optional shadow window use. `tcp_cdg_cwnd_event()` resets state on cwnd restart and completes CWR bookkeeping. `tcp_cdg_release()` frees the gradient ring.

## Dependencies
The file depends on TCP congestion-control callbacks and helpers from `<net/tcp.h>`, random number generation for probabilistic backoff, module parameter APIs, and `sched/clock.h`/TCP timestamps for HyStart timing. It uses Reno helpers for undo and base additive increase.

## Integration points
CDG is a pluggable `struct tcp_congestion_ops` consumer of the registry in `tcp_cong.c`. TCP invokes its `pkts_acked`, `cong_avoid`, `cwnd_event`, `ssthresh`, `init`, and `release` callbacks. Its HyStart path updates Linux TCP MIB counters for train and delay detection, making behavior visible through network statistics.

## Risks
`window` must be a power of two between 1 and 256; registration rejects invalid values, but most other module parameters can still be changed to values that alter stability. The optional gradient allocation uses `GFP_NOWAIT` and silently falls back to a one-window behavior if allocation fails. Probabilistic backoff depends on `nexp_u32()` scaling and `backoff_factor`; mistakes can make CDG too timid or too aggressive.

## Test/build signals
Build signals include successful compilation with `CONFIG_TCP_CONG_CDG` and the `BUILD_BUG_ON(sizeof(struct cdg) > ICSK_CA_PRIV_SIZE)` check. Runtime tests should cover module load rejection for invalid `window`, normal connection growth, HyStart exits, loss/CWR event handling, and release without leaks. Network statistics for `TCPHYSTART*` counters can confirm the HyStart paths execute.
