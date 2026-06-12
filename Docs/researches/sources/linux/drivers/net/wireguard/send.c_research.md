# Research: sources/linux/drivers/net/wireguard/send.c

## Purpose
This file implements WireGuard packet transmission: handshake initiation/response/cookie sending, keepalives, staged-packet encryption, transport data encapsulation, and ordered TX completion.

## Important APIs/Data Structures
- `wg_packet_send_queued_handshake_initiation()` schedules handshake initiation work.
- `wg_packet_handshake_send_worker()` sends queued initiations.
- `wg_packet_send_handshake_response()` and `wg_packet_send_handshake_cookie()` emit response/control messages.
- `wg_packet_send_keepalive()`, `wg_packet_purge_staged_packets()`, and `wg_packet_send_staged_packets()` operate on peer staged queues.
- `wg_packet_encrypt_worker()` encrypts queued data packets; `wg_packet_tx_worker()` serializes transmit completion.
- Internal helpers calculate padding, encrypt packets, keep keys fresh, and finalize data packet creation.

## Control Flow
Outbound plaintext is staged by `device.c`. `wg_packet_send_staged_packets()` selects or initiates a keypair, queues packets for encryption while preserving per-peer order, and may trigger handshakes if keys are unavailable or stale. Encrypt workers add WireGuard data headers, counters, padding, and AEAD output, then mark packets crypted/dead. Per-peer TX work drains completed packets in order, sends them through `socket.c`, updates timers/stats, and handles keepalives.

## Dependencies
It depends on queueing, timers, peer/noise state, socket send helpers, cookie construction, and message constants. Kernel dependencies include SKBs, AEAD crypto, workqueues, atomics, endian helpers, and netdevice stats.

## Integration Points
- Called from netdevice transmit (`device.c`), timers, receive handshake handling, and peer cleanup.
- Uses Noise to create handshake messages and retrieve/rotate keypairs.
- Uses socket code for UDP output and timer code for authenticated/data sent events.

## Risks
- Counter exhaustion and rekey timing must be enforced to avoid nonce reuse or stale-key use.
- Ordered transmit completion is split across device crypto queues and per-peer work; state/refcount mistakes can leak or reorder packets.
- Padding and MTU handling influence both privacy and fragmentation behavior.
- Handshake initiation rate limiting must prevent excessive retries while still recovering connectivity.

## Test/Build Signals
- Runtime signals include handshake initiation, keepalive delivery, staged packet flush after key establishment, rekey under traffic, TX stats, and packet drops when queues fill.
- Interoperability tests with a WireGuard peer are the strongest validation.
