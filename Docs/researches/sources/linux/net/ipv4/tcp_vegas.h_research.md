# Research: sources/linux/net/ipv4/tcp_vegas.h

## Purpose

`tcp_vegas.h` defines the shared TCP Vegas private state and exported function prototypes. It lets `tcp_vegas.c` provide reusable Vegas sampling and diagnostics to other congestion-control modules, including YeAH.

## Important APIs/Data Structures

- `struct vegas` stores per-connection Vegas state:
  - `beg_snd_nxt`, `beg_snd_una`, and `beg_snd_cwnd` capture RTT-window boundaries and cwnd snapshots.
  - `doing_vegas_now` indicates whether Vegas sampling is active.
  - `cntRTT`, `minRTT`, and `baseRTT` hold RTT sample count, current-window minimum RTT, and long-term base RTT.
- Function prototypes cover initialization, CA state changes, ACK sample handling, cwnd restart/tx-start events, and inet diag info export.

## Control Flow

The header itself has no executable control flow. Consumers embed `struct vegas` in their congestion-control private data or use it directly as the private data layout. They call the declared functions from TCP congestion-control callbacks: init, `pkts_acked`, `set_state`, `cwnd_event`, `cwnd_event_tx_start`, and `get_info`.

## Dependencies

The prototypes require TCP core types such as `struct sock`, `struct ack_sample`, `enum tcp_ca_event`, and `union tcp_cc_info`, which are expected to be available to including files through TCP headers.

## Integration Points

- Included by `tcp_vegas.c` for the primary Vegas implementation.
- Included by `tcp_yeah.c`, where `struct yeah` embeds `struct vegas` as its first field so Vegas helper functions can operate on the private area.
- Provides the shared diagnostic API for `INET_DIAG_VEGASINFO`.

## Risks

- The struct layout is ABI-like within congestion-control private storage. Algorithms embedding it as the first field depend on that placement.
- Adding fields can exceed `ICSK_CA_PRIV_SIZE` in users; implementation files guard with `BUILD_BUG_ON`.
- The header does not include all prerequisite type definitions itself, so include ordering depends on users including TCP core headers first.

## Test/Build Signals

- Compile tests should include both direct Vegas and YeAH users.
- `BUILD_BUG_ON(sizeof(struct vegas) > ICSK_CA_PRIV_SIZE)` in `tcp_vegas.c` is the primary size guard.
- YeAH's build-time size check indirectly validates embedded Vegas state plus YeAH fields.
