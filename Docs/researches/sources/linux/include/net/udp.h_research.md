# Research: sources/linux/include/net/udp.h

## Purpose
This header defines the core UDP socket, hash-table, checksum, receive, transmit, offload, proc, and encapsulation interfaces shared by IPv4 and IPv6 UDP implementations.

## Important APIs/Data Structures
- `struct udp_skb_cb` stores UDP skb metadata in `skb->cb`.
- `struct udp_hslot`, `struct udp_hslot_main`, and `struct udp_table` define primary, secondary, and optional IPv4-only UDP hash tables.
- Global protocol/sysctl declarations include `udp_table`, `udp_prot`, `sysctl_udp_mem`, `sysctl_udp_rmem_min`, and `sysctl_udp_wmem_min`.
- Helpers cover checksum completion, outgoing checksums, source-port hashing, queue length, bound-device matching, receive dequeue, segmentation, and stats.
- Prototypes expose UDP lookup, sendmsg, receive, disconnect, getsockopt/setsockopt, proc iteration, offload init, and BPF proto update.

## Control Flow
Socket bind/hash paths use the table helpers to choose hash slots and maintain port/four-tuple indexes. TX paths compute source ports, cmsgs, checksums, pending frames, and GSO segmentation. RX paths perform early demux, socket lookup, checksum validation, queueing, dequeueing, drop accounting, and tunnel segmentation handling. Optional encapsulation enables UDP tunnel receive callbacks for IPv4 and IPv6.

## Dependencies
The header depends on skbuff, socket, inet, checksum, namespace, per-CPU MIB stats, IPv6 optional configuration, BPF socket integration, GSO/GRO metadata, and UDP-Lite semantics.

## Integration Points
It is the shared boundary for `udp.c`, `udp_diag`, IPv6 UDP, UDP tunnel code, socket options, procfs, offload modules, and BPF sockmap/psock integration.

## Risks
Hash-table variants differ by configuration, so callers must use helpers rather than directly indexing fields. Checksum-zero and checksum-unnecessary paths vary by protocol family and offload state. `skb->cb` overlays require disciplined ownership. Encapsulation reference counting and BPF proto replacement can affect socket lifetime and callbacks.

## Test/Build Signals
Build should cover IPv4-only, IPv6-enabled, UDP-Lite, GRO/GSO, and BPF configurations. Runtime tests should cover bind collisions, wildcard and connected lookup, checksum errors, GSO segmentation, UDP tunnels, proc iteration, memory pressure drops, and BPF proto update/restore.
