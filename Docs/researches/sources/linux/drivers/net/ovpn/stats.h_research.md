# Research: sources/linux/drivers/net/ovpn/stats.h

## Purpose
This header defines per-peer stat counters and inline helpers for incrementing peer and netdevice drop statistics.

## Important APIs/Data Structures
- `struct ovpn_peer_stat` stores atomic byte and packet counters.
- `struct ovpn_peer_stats` groups RX and TX counters.
- `ovpn_peer_stats_increment()`, `_rx()`, and `_tx()` update bytes and packet counts.
- `ovpn_dev_dstats_tx_dropped()` and `ovpn_dev_dstats_rx_dropped()` wrap netdev dstats drop updates with bottom halves disabled.

## Control Flow
Peer counter increments atomically add the byte count and increment packet count. Device drop helpers enter a BH-disabled section, call the relevant `dev_dstats_*_dropped()` helper, and re-enable BH.

## Dependencies
It depends on Linux netdevice and atomic APIs. It is used from packet paths where bottom-half context can matter.

## Integration Points
Peer allocation initializes these structures, crypto/transport paths increment per-peer stats, UDP/TCP error paths bump device drop stats, and netlink reports all per-peer counters.

## Risks
Byte and packet counters are updated separately, so a reader can observe slightly inconsistent snapshots. Device drop helpers must only wrap helpers that are safe in the BH-disabled context.

## Test/Build Signals
Runtime signals include accurate peer RX/TX byte and packet growth and device dropped counters increasing on malformed, unroutable, or transport-failed packets.
