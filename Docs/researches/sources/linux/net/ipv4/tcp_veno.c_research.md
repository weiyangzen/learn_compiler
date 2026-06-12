# Research: sources/linux/net/ipv4/tcp_veno.c

## Purpose

`tcp_veno.c` implements TCP Veno congestion control. Veno uses Vegas-style RTT queue estimation to distinguish likely random/wireless losses from congestion losses, increasing cwnd more cautiously in congestive states and reducing cwnd less severely when loss appears non-congestive.

## Important APIs/Data Structures

- `V_PARAM_SHIFT` and fixed `beta` define Veno's fixed-point queue threshold.
- `struct veno` stores sampling state: active flag, RTT count, minimum RTT, base RTT, alternating increase flag, and latest `diff`.
- `tcp_veno_init()`, `tcp_veno_pkts_acked()`, `tcp_veno_state()`, `tcp_veno_cwnd_event()`, `tcp_veno_cwnd_event_tx_start()`, `tcp_veno_cong_avoid()`, and `tcp_veno_ssthresh()` implement the congestion-control callbacks.
- `struct tcp_congestion_ops tcp_veno` registers the `"veno"` algorithm.

## Control Flow

Initialization sets `basertt` to a sentinel maximum, enables Veno sampling, and initializes the alternating increment flag. ACK sampling records positive RTT samples, updates `basertt`, tracks current-window `minrtt`, and increments `cntrtt`.

During congestion avoidance, Veno first falls back to Reno if disabled or returns if not cwnd-limited. With too few RTT samples it behaves like Reno. Otherwise it computes target cwnd and `diff` in fixed-point units. In slow start it lets TCP slow start consume ACKed packets. In congestion avoidance, `diff < beta` is treated as non-congestive and uses normal additive increase every RTT; `diff >= beta` alternates growth every other RTT by toggling `inc`.

On loss, `tcp_veno_ssthresh()` uses the last `diff`: non-congestive loss reduces cwnd by one fifth, while congestive loss halves cwnd. State hooks enable sampling only in `TCP_CA_Open` and restart after idle/cwnd restart events.

## Dependencies

The file depends on module support, SKB and inet diag headers, TCP congestion-control registration, Reno helpers, ACK samples, cwnd-limited checks, and `ICSK_CA_PRIV_SIZE`.

## Integration Points

- Registered as a selectable congestion-control algorithm named `"veno"`.
- Uses TCP core ACK sampling and CA state/event callbacks.
- Relies on Reno helpers for fallback, undo, slow start, and additive increase.

## Risks

- `cntrtt` is not reset in the shown congestion-avoidance path, while `minrtt` is reset; this is intentional-looking local behavior but means the sample-count threshold becomes permanently satisfied after early samples.
- Queue inference depends on a stable `basertt`; path changes can misclassify congestion.
- Wireless/random loss classification is heuristic and can be unfair or underreactive on congested paths.
- Private state must fit in `ICSK_CA_PRIV_SIZE`, checked at module init.

## Test/Build Signals

- Build should pass the `BUILD_BUG_ON(sizeof(struct veno) > ICSK_CA_PRIV_SIZE)` guard.
- Runtime tests should cover RTT sampling, Reno fallback with insufficient samples, non-congestive versus congestive ssthresh calculation, alternating cwnd increase, idle restart, and module registration by name `"veno"`.
