# Research: sources/linux/drivers/net/wireguard/queueing.h

## Purpose
This header declares WireGuard packet queue APIs and provides inline packet/SKB helpers for protocol validation, SKB scrubbing, CPU selection, and enqueueing between device and peer queues.

## Important APIs/Data Structures
- `enum packet_state` and `struct packet_cb` define SKB control-block metadata for crypto workers.
- `PACKET_CB()` and `PACKET_PEER()` access WireGuard packet state.
- Queue APIs expose crypt queue allocation/free and send/receive worker entry points.
- `wg_check_packet_protocol()` validates skb protocol against parsed tunnel protocol.
- `wg_reset_packet()` scrubs packet metadata before encapsulation/decapsulation handoff.
- `wg_queue_enqueue_per_device_and_peer()`, `wg_queue_enqueue_per_peer_tx()`, and `wg_queue_enqueue_per_peer_rx()` coordinate ordered parallel packet processing.

## Control Flow
Transmit/receive paths initialize `PACKET_CB`, enqueue SKBs to per-peer ordered queues and device-level crypt queues, schedule per-CPU work, then later signal peer-level TX work or NAPI when crypto completion changes packet state. Inline CPU helpers spread work across online CPUs while maintaining per-peer serialization points.

## Dependencies
It includes peer definitions, Linux SKB/IP/IPv6 helpers, and tunnel protocol parsing APIs. It references workqueue, NAPI, ptr-ring, atomic, and CPU mask behavior through included kernel headers.

## Integration Points
- Included by device, send, receive, peer, and main files.
- Bridges device-wide crypto workers with per-peer TX/RX completion ordering.
- Provides declarations for send/receive functions implemented in separate files.

## Risks
- Uses `skb->cb`; other code must not expect unrelated control-block content after WireGuard takes ownership.
- Atomic state transitions are used as wake-up ordering signals; memory ordering changes are risky.
- CPU-selection helpers intentionally tolerate benign races; adding locking can affect performance.

## Test/Build Signals
- Compile coverage catches missing worker declarations and struct field drift.
- Runtime signals include ordered packet delivery under multi-core crypto, GSO transmit, NAPI receive, and queue saturation.
