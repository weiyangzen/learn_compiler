# Research: sources/linux/include/linux/udp.h

## Purpose
This header defines kernel UDP socket state, hash helpers, encapsulation/GRO controls, checksum flags, and tunnel lookup helpers.

## Important APIs/data structures
- `struct udp_sock` extends `struct inet_sock` with UDP corking, pending state, encapsulation callbacks, GRO callbacks, queueing state, reuseport/local-port-address nodes, checksum flags, tunnel state, and drop counters.
- `struct udp_prod_queue` stores lockless producer queue state and memory accounting.
- Hash helpers include `udp_hashfn()` and port/address iteration macros.
- Inline helpers manage peek offsets, IPv6 checksum disable flags, UDP GRO cmsgs, encapsulation static-key checks, unexpected GSO validation, GSO allowances, and UDP tunnel socket lookup.

## Control flow
UDP send/receive paths access `udp_sk()`, use hash helpers for socket lookup, inspect or set socket flags, route encapsulated packets to tunnel callbacks, handle GRO/GSO eligibility, and expose packet segmentation size through control messages when appropriate.

## Dependencies
The header includes inet socket, sk_buff, net namespace hash, and UAPI UDP definitions. It depends on IPv6, base-small, net UDP tunnel, static-key, RCU, and socket/sk_buff infrastructure.

## Integration points
It integrates IPv4/IPv6 UDP, UDP tunnel protocols, GRO/GSO offload, reuseport/local-port-address lookup, socket control messages, checksum policy, and network namespace state.

## Risks
Socket flags are bit-packed and must be updated atomically through helpers. Encapsulation and tunnel callbacks run in receive/error paths and must handle skb ownership correctly. GSO/GRO acceptance must match device and protocol constraints. Config-dependent fields affect layout and behavior.

## Test/build signals
Signals include IPv4/IPv6 UDP builds, tunnel-enabled and disabled configs, checksum flag behavior, GRO/GSO packet tests, reuseport/local-address lookup, cmsg delivery for `UDP_GRO`, and RCU-safe tunnel socket lookup.
