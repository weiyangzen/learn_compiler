# Research: sources/linux/net/netfilter/xt_cluster.c

## Purpose
`xt_cluster.c` implements the `cluster` match, selecting which cluster node should process a connection based on a hash of the conntrack original source address.

## Important APIs/Data Structures
It consumes `struct xt_cluster_match_info` containing total node count, node mask, hash seed, and inversion flag. Hashing uses `jhash_1word()` for IPv4 and `jhash2()` for IPv6, then `reciprocal_scale()`.

## Control Flow
Runtime first converts multicast-link packets addressed to unicast IPs from `PACKET_MULTICAST` to `PACKET_HOST`. It then gets conntrack state, hashes the master connection if present or the current connection otherwise, and checks whether the selected node bit is in `node_mask`, applying inversion. Checkentry validates node count and mask bounds, then acquires conntrack support; destroy releases it.

## Dependencies
The file depends on x_tables, nf_conntrack, IPv4/IPv6 address helpers, jhash, and skb packet type metadata.

## Integration Points
It registers `cluster` for IPv4 and optional IPv6. It is designed for mirrored or multicast-delivered cluster traffic where all nodes observe the same packets.

## Risks
The match intentionally mutates `skb->pkt_type`, unusual for a match. It requires conntrack; untracked packets do not match. Node masks must fit within total node count.

## Test/Build Signals
Build with conntrack and IPv6 variants. Test node mask validation, conntrack absence, master connection hashing, IPv4/IPv6 distribution, inversion, and multicast packet-type rewriting.
