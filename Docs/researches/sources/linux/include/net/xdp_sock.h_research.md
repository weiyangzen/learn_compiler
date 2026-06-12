# Research: sources/linux/include/net/xdp_sock.h

## Purpose
This header defines AF_XDP internal socket, UMEM, xskmap, generic receive/redirect hooks, and TX metadata helper APIs.

## Important APIs/Data Structures
- `struct xdp_umem` stores userspace packet memory, chunk geometry, page array, user ownership, flags, metadata length, zero-copy state, and DMA-map list.
- `struct xsk_map` is a BPF map containing RCU-protected `xdp_sock` pointers.
- `struct xdp_sock` embeds `struct sock`, RX/TX/fill/completion queues, device/queue binding, UMEM/pool, state, statistics, generic-TX partial skb state, map linkage, budget, and control mutex.
- `struct xsk_tx_metadata_ops` defines driver hooks for timestamp, checksum, and launch-time TX metadata.
- Helpers process generic receive, map redirect/flush, and TX metadata request/completion.

## Control Flow
AF_XDP sockets are created, supplied with UMEM, bound to a netdevice queue, and optionally associated with BPF xskmaps. XDP redirect paths call `__xsk_map_redirect()` and later flush queued redirects. Generic mode receives `xdp_buff` through `xsk_generic_rcv()`. TX paths inspect metadata before device submission and fill completion metadata when hardware completes timestamped packets.

## Dependencies
The header depends on BPF maps, workqueues, IF_XDP UAPI descriptors/metadata, socket core, mutex/spinlock/list primitives, skbuffs, and optional `CONFIG_XDP_SOCKETS`.

## Integration Points
It bridges AF_XDP socket code, XDP redirect maps, generic XDP receive, driver TX metadata offloads, and UMEM/buffer-pool management from `xsk_buff_pool.h`.

## Risks
Socket state transitions and queue ownership are concurrency-sensitive. Shared UMEM, map RCU pointers, and generic TX partial skb state need strict locking. Metadata helpers silently ignore absent operations, so drivers must advertise capabilities consistently. Disabled configurations return unsupported/no-op stubs.

## Test/Build Signals
Build should cover `CONFIG_XDP_SOCKETS` enabled and disabled. Runtime tests should bind/unbind sockets, redirect through xskmap, generic RX/TX, shared UMEM, TX budget fairness, metadata timestamp/checksum/launch-time requests, and map update races.
