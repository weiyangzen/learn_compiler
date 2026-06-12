# Research: sources/linux/include/linux/igmp.h

## Purpose
This header defines in-kernel IGMP and IPv4 multicast membership state structures, packet header accessors, IGMPv3 exponential decoding helpers, and multicast group management APIs.

## Important APIs/Data Structures
`igmp_hdr()`, `igmpv3_report_hdr()`, and `igmpv3_query_hdr()` access transport headers in SKBs. `ip_sf_socklist`, `ip_mc_socklist`, `ip_sf_list`, and `ip_mc_list` represent socket source filters, socket memberships, per-interface source state, timers, counters, and RCU-protected membership lists. Macros decode IGMPv3 QQIC/MRC fields. Declarations cover multicast membership join/leave/source filtering, device init/up/down/remap, group refcount changes, IGMP receive, and packet validation.

## Control Flow
Receive paths parse SKBs through header helpers and may call `igmp_rcv()` or `ip_mc_check_igmp()`. Socket option paths join/leave groups and update filter lists. Device lifecycle paths initialize, destroy, and transition multicast state. `ip_mc_may_pull()` validates transport length before pulling bytes.

## Dependencies
It depends on SKB, timers, IPv4, IP headers, refcounts, sockptr, and IGMP UAPI definitions.

## Integration Points
IPv4 multicast sockets, network device lifecycle, IGMP query/report processing, source-specific multicast filtering, and bridge/multicast-adjacent logic integrate through these APIs.

## Risks
RCU lifetime, timer cancellation, source-list counts, and SKB length validation are high-risk. IGMPv3 exponential macros must match protocol encoding.

## Test/Build Signals
Signals include IPv4 multicast builds, join/leave socket tests, SSM filter tests, IGMP query/report packet tests, and KASAN/RCU reports under interface teardown.
