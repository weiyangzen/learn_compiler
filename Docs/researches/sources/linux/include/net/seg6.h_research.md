# Research: sources/linux/include/net/seg6.h

## Purpose
This header defines core SR-IPv6 helpers and per-net data for Segment Routing Header processing, encapsulation, local actions, checksum updates, and nexthop lookup.

## Important APIs/data structures
- `update_csum_diff4()` and `update_csum_diff16()` update an skb checksum after 32-bit or IPv6-address changes.
- `struct seg6_pernet_data` holds a lock, RCU tunnel source address, and optional HMAC hashtable.
- `seg6_pernet()` returns per-net SRv6 data when IPv6 is enabled.
- Init/exit APIs cover core, ip tunnel, and local action support, with stubs when lwtunnel support is disabled.
- SRH APIs validate, find, emit ICMP context, encapsulate, inline-insert, and lookup nexthops.
- `seg6_get_daddr()` returns the original SRH destination for ICMP processing when an SRH was present.

## Control flow
SRv6 packet paths retrieve per-net state, validate or find an SRH, perform inline or encapsulation operations, update checksums when addresses change, and use nexthop lookup for forwarding. ICMP error handling can recover the destination from the SRH rather than the IPv6 header.

## Dependencies
The header depends on Linux net, IPv6, SRH UAPI, rhashtable types, skb checksum helpers, and `inet6_skb_parm`.

## Integration points
It integrates IPv6 SRH processing, lightweight tunnel actions, local SRv6 behavior, optional HMAC state from `seg6_hmac.h`, and net namespace storage under `net->ipv6.seg6_data`.

## Risks
Checksum updates must match exactly the fields changed. `seg6_pernet()` returns `NULL` without IPv6, so callers must respect configuration. SRH validation length and reduced-mode handling are critical for packet safety.

## Test/build signals
Build variants include IPv6 disabled, SRv6 lwtunnel disabled, and HMAC enabled. Runtime signals include SRH validation, encap/inline insertion, ICMP error destination recovery, tunnel source configuration, and nexthop lookup.
