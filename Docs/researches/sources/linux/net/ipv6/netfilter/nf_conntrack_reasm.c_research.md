# Research: sources/linux/net/ipv6/netfilter/nf_conntrack_reasm.c

## Purpose
This file provides IPv6 fragment reassembly for netfilter connection tracking and defragmentation users. It is separate from normal IPv6 local-delivery reassembly so conntrack can inspect full packets at PRE_ROUTING and LOCAL_OUT without consuming the packet as the IPv6 fragment protocol handler would.

## Important APIs/Data Structures
The global fragment engine is `nf_frags`, an `inet_frags` instance with cache name `nf-frags`. Per namespace state is stored in `struct nft_ct_frag6_pernet`, accessed through `nf_frag_pernet_id`, and includes an `fqdir` plus optional sysctl header. Fragment queues are `struct frag_queue` objects keyed by fragment ID, source, destination, defrag user, and sometimes input interface. The exported entry point is `nf_ct_frag6_gather()`. Module-level lifecycle helpers are `nf_ct_frag6_init()` and `nf_ct_frag6_cleanup()`.

## Control Flow
`nf_ct_frag6_gather()` rejects jumbo payload cases, locates the fragment header with `find_prev_fhdr()`, rejects truncated first fragments, pulls the fragment header, finds or creates a queue via `fq_find()`, and locks the queue. `nf_ct_frag6_queue()` validates offsets and 8-byte alignment, updates checksum accounting, inserts fragments into the inet fragment tree, records ECN/max-size/first-fragment metadata, and returns `-EINPROGRESS` while waiting for more data. Once first and last fragments are present and `meat == len`, `nf_ct_frag6_reasm()` removes the fragment header, repairs the next-header field, recomputes payload length and ECN, marks the skb fragmented, and returns the reassembled skb to the caller.

## Dependencies
It depends on `net/ipv6_frag.h` for shared fragment queue infrastructure, `nf_defrag_ipv6.h` for exported defrag interfaces, net namespace generic storage, sysctl registration, checksum helpers, and IPv6 extension-header parsing helpers.

## Integration Points
`nf_defrag_ipv6_hooks.c` calls `nf_ct_frag6_gather()` from netfilter hooks. The file exports the gather function to other GPL modules and provides init/cleanup used by the defrag module. Sysctls under `net/netfilter` expose timeout and memory thresholds.

## Risks
Fragment overlap, duplicate fragments, oversize payloads, incomplete first fragments, ECN conflicts, and checksum-state transitions are high-risk areas. The code steals skb ownership after queue insertion, so return values must preserve the `-EINPROGRESS` contract. Interface scoping is part of the queue key only for multicast/link-local destinations, which is important for correctness across interfaces.

## Test/Build Signals
Signals include successful build with conntrack defrag, sysctl registration of `nf_conntrack_frag6_*`, reassembly of fragmented TCP/UDP traffic before conntrack, duplicate/overlap rejection, timeout cleanup, memory threshold behavior, and namespace teardown without fragment queue leaks.
