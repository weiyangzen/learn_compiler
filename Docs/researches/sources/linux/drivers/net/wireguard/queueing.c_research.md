# Research: sources/linux/drivers/net/wireguard/queueing.c

## Purpose
This file implements WireGuard queue allocation and the custom previous-queue used to preserve per-peer packet ordering around parallel crypto workers.

## Important APIs/Data Structures
- `wg_packet_percpu_multicore_worker_alloc()` allocates per-CPU worker wrappers.
- `wg_packet_queue_init()` initializes a `crypt_queue` ptr-ring and per-CPU workers.
- `wg_packet_queue_free()` destroys a queue and optionally purges queued SKBs.
- `wg_prev_queue_init()`, `wg_prev_queue_enqueue()`, and `wg_prev_queue_dequeue()` implement the per-peer ordered queue.

## Control Flow
Device setup initializes encrypt, decrypt, and handshake queues with worker callbacks. Enqueue code in `queueing.h` first puts an SKB on a peer `prev_queue`, then on a device-level ptr-ring, and schedules a per-CPU worker. Crypto workers later mark packet state; peer-side consumers dequeue in original order once each packet is crypted or dead.

## Dependencies
It depends on device queue structs, SKB list primitives, ptr-ring, per-CPU allocation, workqueues, atomics, and queue length constants from message definitions through queueing headers.

## Integration Points
- `device.c` allocates/frees device crypt queues.
- `send.c` and `receive.c` use the queues for encryption/decryption fan-out and ordered completion.
- `peer.c` initializes per-peer `prev_queue` instances.

## Risks
- Queueing code deliberately mixes multi-producer and single-consumer assumptions; violating those assumptions can corrupt SKB links.
- Failure after enqueueing to the peer queue but before ptr-ring insertion must be handled by callers to avoid stuck packets.
- Purge behavior differs by queue and teardown phase; freeing queued SKBs too early can race with workers.

## Test/Build Signals
- DEBUG packet counter selftest indirectly validates receive counter logic, not queue ordering itself.
- Runtime signals include high-throughput parallel encryption/decryption, peer removal under queued traffic, and queue-full paths returning `-ENOSPC`/`-EPIPE`.
