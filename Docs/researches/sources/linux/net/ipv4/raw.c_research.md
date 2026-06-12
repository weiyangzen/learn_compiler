# Research: sources/linux/net/ipv4/raw.c

## Purpose
This file implements IPv4 raw sockets. Raw sockets receive packets by IP protocol number, can send either kernel-built IPv4 packets or user-supplied IP headers with `IP_HDRINCL`, expose ICMP filtering, handle ICMP errors, and publish `/proc/net/raw`.

## Important APIs and data structures
- `struct raw_hashinfo raw_v4_hashinfo` is the global IPv4 raw socket hash table.
- `raw_hash_sk()`, `raw_unhash_sk()`, and `raw_v4_match()` manage and match sockets.
- `raw_local_deliver()`, `raw_v4_input()`, `raw_rcv()`, and `raw_icmp_error()` implement receive/error delivery.
- `raw_sendmsg()` and `raw_send_hdrinc()` implement normal and `IP_HDRINCL` send paths.
- `struct raw_frag_vec` carries send iterator and probed ICMP header bytes into fragmentation callbacks.
- `struct proto raw_prot` wires raw sockets into inet operations.
- Procfs seq operations expose raw sockets when `CONFIG_PROC_FS` is enabled.

## Control flow
Receive delivery hashes by protocol, walks matching sockets under RCU, enforces receive-buffer limits, applies ICMP type filtering for ICMP raw sockets, applies multicast source filtering, clones the skb, clears conntrack state, and queues it to each accepted socket. ICMP errors walk the same hash table using the quoted protocol tuple and map ICMP types/codes to socket errors, PMTU updates, redirects, and optional error-queue messages.

Sendmsg validates length and flags, resolves destination from `msg_name` or connected state, gathers IP control messages and options, chooses source address and output interface, builds a `flowi4`, optionally probes ICMP type/code for route lookup, routes the packet, enforces broadcast permission, and either calls `raw_send_hdrinc()` for user-supplied IP headers or appends payload through `ip_append_data()`. The `IP_HDRINCL` path copies the entire packet, validates header length, fills missing source, total length, ID, and checksum fields, and sends through the IPv4 local-out Netfilter hook.

## Dependencies
The file depends on inet socket infrastructure, IPv4 routing/options/output, ICMP and multicast helpers, xfrm policy checks, Netfilter local-out hooks, checksum helpers, raw socket definitions, procfs seq files, compatibility ioctl support, and optional multicast routing ioctl handlers.

## Integration points
`raw_prot` is the inet protocol implementation for raw sockets. IPv4 input calls `raw_local_deliver()` for raw protocol delivery, ICMP calls `raw_icmp_error()`, raw socket diagnostics consume `raw_v4_hashinfo` and `raw_v4_match()`, and `/proc/net/raw` uses the exported seq helpers.

## Risks
Raw sockets expose broad packet surface, so bounds checks on user-provided IP headers and skb header access are critical. `IP_HDRINCL` deliberately avoids combining IP options with user headers. Delivery clones packets for each socket and can drop under receive-buffer pressure. Error behavior differs for connected sockets and `IP_RECVERR`. The source snapshot shows an extra brace near `raw_abort()`, which is a build-quality signal for this checked-in tree.

## Test and build signals
Build coverage should include raw sockets with procfs, compat ioctl, multicast routing, and Netfilter enabled/disabled combinations. Runtime checks should cover protocol-based receive fanout, ICMP filter behavior, multicast source filtering, connected and unconnected error delivery, `IP_HDRINCL` header validation, broadcast permission checks, `/proc/net/raw` output, and raw socket destroy via inet diag when enabled.
