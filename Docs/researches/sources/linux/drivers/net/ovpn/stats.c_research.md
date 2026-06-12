# Research: sources/linux/drivers/net/ovpn/stats.c

## Purpose
This file initializes per-peer ovpn RX/TX byte and packet counters.

## Important APIs/Data Structures
- `ovpn_peer_stats_init()` zeroes the `rx.bytes`, `rx.packets`, `tx.bytes`, and `tx.packets` atomic64 counters in `struct ovpn_peer_stats`.

## Control Flow
The function performs four atomic64 sets and returns. Counter increments are inline helpers in `stats.h`.

## Dependencies
It depends on Linux atomic operations and the local stats header.

## Integration Points
`ovpn_peer_new()` initializes both VPN and link stats for each peer through this function. Netlink peer serialization reads these counters when replying to peer get/dump requests.

## Risks
The function is simple, but callers must initialize stats before concurrent packet paths can increment them. Counters are atomic but not snapshot-consistent across multiple fields when reported.

## Test/Build Signals
Build coverage is enough for symbol availability. Runtime signals are newly created peers reporting zeroed VPN/link counters and counters increasing through receive/transmit paths after initialization.
