# Research: sources/linux/tools/include/uapi/linux/rtnetlink.h

## Purpose
This header defines the routing netlink ABI used to create, delete, query, and subscribe to network links, addresses, routes, neighbours, rules, traffic-control objects, nexthops, VLANs, tunnels, and related state.

## Important APIs/Data Structures
Important message families include `RTM_NEWLINK`, `RTM_NEWADDR`, `RTM_NEWROUTE`, `RTM_NEWNEIGH`, `RTM_NEWQDISC`, `RTM_NEWTFILTER`, `RTM_NEWACTION`, `RTM_NEWNEXTHOP`, `RTM_NEWVLAN`, and `RTM_NEWTUNNEL`. Structures include generic `struct rtattr`, route shell `struct rtmsg`, nexthop `struct rtnexthop`, `struct rtvia`, cache/metrics stats, `struct ifinfomsg`, prefix records, traffic-control `struct tcmsg`, ND user option messages, and action root `struct tcamsg`. Attribute macros such as `RTA_OK`, `RTA_NEXT`, `RTA_DATA`, `RTNH_NEXT`, and `TCA_RTA` define wire parsing.

## Control Flow
There is no executable logic. Userspace builds netlink messages with a message type, fixed header, and nested attributes. The kernel replies with acknowledgements, dumps, multicast notifications, or errors.

## Dependencies
It includes `<linux/types.h>`, `<linux/netlink.h>`, `<linux/if_link.h>`, `<linux/if_addr.h>`, and `<linux/neighbour.h>`.

## Integration Points
It is the base contract for iproute2, network managers, route daemons, tc tooling, and namespace-aware network configuration. It integrates directly with `pkt_sched.h` and `pkt_cls.h` for traffic-control payloads.

## Risks
Alignment macros and length checks are critical; malformed attribute traversal can overrun buffers. Message and attribute numbers are ABI-stable. Some groups have legacy bitmask multicast values plus newer enum groups, so tools must handle both.

## Test/Build Signals
Build validation comes from netlink client compilation. Runtime signals include successful route/link/address dumps, strict parsing of nested attributes, multicast subscription behavior, and traffic-control create/dump/delete cycles.
