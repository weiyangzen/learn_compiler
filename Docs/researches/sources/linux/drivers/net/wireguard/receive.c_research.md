# Research: sources/linux/drivers/net/wireguard/receive.c

## Purpose
This file implements WireGuard packet receive processing for handshake, cookie, and encrypted data messages.

## Important APIs/Data Structures
- `wg_packet_receive()` is the UDP receive entry point after socket demux.
- `wg_packet_handshake_receive_worker()` handles queued handshake work.
- `wg_packet_decrypt_worker()` performs parallel data decryption.
- `wg_packet_rx_poll()` is the NAPI poller that serializes decrypted packet delivery per peer.
- Internal helpers validate headers, prepare SKBs, update RX stats, keep keys fresh, decrypt data packets, validate replay counters, and consume accepted data.

## Control Flow
The socket receive callback passes an SKB to `wg_packet_receive()`. Header validation classifies message type. Handshakes are rate-limited, cookie/MAC checked, queued to the handshake ring, and processed by handshake workers that call Noise consume/create/session functions. Data packets resolve a keypair by index, are queued for device-level decryption and per-peer ordering, then NAPI consumes decrypted packets, validates counters and source allowed IPs, updates timers/stats, and injects plaintext into the networking stack.

## Dependencies
It depends on queueing, timers, socket endpoint helpers, peer lookup, cookie/MAC handling, Noise keypairs, allowed-IP source checks, and WireGuard message formats. Kernel dependencies include SKB, NAPI, IP/IPv6, GRO, netdevice stats, crypto AEAD helpers, and RCU.

## Integration Points
- `socket.c` calls receive entry points from UDP encapsulation.
- `send.c` provides handshake responses/cookies and keep-key-fresh counterpart behavior.
- `timers.c` is notified of authenticated packet and data receive events.
- `peerlookup.c` resolves key indexes to peers/keypairs.

## Risks
- Replay validation and counter window logic are security-critical.
- Packet type/length validation must reject malformed SKBs before accessing headers.
- Decryption completion crosses worker, peer queue, NAPI, and peer lifetime boundaries.
- Source allowed-IP validation prevents peer spoofing inside the tunnel; regressions are high impact.

## Test/Build Signals
- DEBUG counter selftest targets replay counter behavior used here.
- Runtime signals include successful handshakes, cookie replies under load, data decryption, replay drops, allowed-IP source drops, and RX stats/timers updates.
