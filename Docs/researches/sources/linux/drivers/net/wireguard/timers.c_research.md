# Research: sources/linux/drivers/net/wireguard/timers.c

## Purpose
This file implements WireGuard per-peer timers for handshake retransmission, keepalive, new-handshake scheduling, key zeroing, and persistent keepalive.

## Important APIs/Data Structures
- Timer callbacks: retransmit handshake, send keepalive, start new handshake, zero key material, and send persistent keepalive.
- Event APIs: `wg_timers_data_sent()`, `data_received()`, `any_authenticated_packet_sent()`, `any_authenticated_packet_received()`, `handshake_initiated()`, `handshake_complete()`, `session_derived()`, and `any_authenticated_packet_traversal()`.
- Lifecycle APIs: `wg_timers_init()` and `wg_timers_stop()`.

## Control Flow
Peer creation initializes timers. Send/receive paths notify timer events as authenticated packets and data move. Timer callbacks schedule handshake retries with jitter, send keepalives after data receive, request new handshakes before key expiry, clear old key material after reject time, and periodically send persistent keepalives. Stop deletes timers and cancels pending zero-key work.

## Dependencies
It depends on peer, queueing send functions, Noise key clearing/reset helpers, message timing constants, kernel timers, jiffies, random jitter, workqueues, and netdevice logging.

## Integration Points
- Peer lifecycle initializes/stops timers.
- Send/receive code reports events and sends keepalives/handshakes through queueing APIs.
- Device stop and peer removal clear timers and key material.

## Risks
- Timer state must not fire after peer teardown; delete/cancel ordering is important.
- Rekey and keepalive timing constants affect both security and NAT traversal behavior.
- Handshake retry caps prevent endless retries; wrong accounting can either stall or flood.
- Zeroing key material must not race with active keypair use.

## Test/Build Signals
- Runtime signals include persistent keepalive cadence, handshake retry logs, successful rekey before expiry, and key zeroing after inactivity.
- Build checks timer/work function signatures against peer struct fields.
