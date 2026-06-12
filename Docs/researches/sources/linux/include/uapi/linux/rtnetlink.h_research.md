# Research: sources/linux/include/uapi/linux/rtnetlink.h

## Purpose
`rtnetlink.h` defines the main routing netlink ABI used to manage and observe Linux networking state. It covers links, addresses, routes, neighbours, rules, traffic control, multicast groups, nexthops, tunnels, VLANs, and related notification families.

## Important APIs/Data Structures
The header assigns `RTM_*` message numbers and family helpers, defines `struct rtattr` plus `RTA_*` parsing/alignment macros, and exports message records including `rtmsg`, `rtnexthop`, `rtvia`, `rta_cacheinfo`, `rtgenmsg`, `ifinfomsg`, `prefixmsg`, `tcmsg`, and `nduseroptmsg`. Enums and macros describe route types (`RTN_*`), protocols (`RTPROT_*`), scopes, route tables, route attributes (`RTA_*`), metrics (`RTAX_*`), nexthop flags, traffic-control attributes, and rtnetlink multicast groups (`RTNLGRP_*`).

## Control Flow
Userspace sends netlink messages with an `nlmsghdr`, one of the rtnetlink payload structures, and zero or more aligned `rtattr` attributes. Kernel rtnetlink handlers validate message type, family, payload length, and attributes, perform the requested create/delete/get/set operation, and return acknowledgements, dumps, or multicast notifications. Dump flows iterate kernel objects and emit multipart netlink responses.

## Dependencies
The header depends on `linux/types.h`, `linux/netlink.h`, `linux/if_link.h`, `linux/if_addr.h`, and `linux/neighbour.h`. It inherits netlink alignment, attribute nesting, and multicast group semantics.

## Integration Points
It is the core ABI for `iproute2`, network managers, routing daemons, container runtimes, traffic-control tools, monitoring agents, and kernel networking subsystems that publish notifications.

## Risks
Attribute parsing is length- and alignment-sensitive; incorrect use of `RTA_OK`, `RTA_NEXT`, or payload macros can overrun messages. New attributes must preserve numeric stability and backward compatibility. Dumps can race with changing network state, and userspace must handle multipart responses, extended ACKs, and unsupported attributes.

## Test/Build Signals
Signals include UAPI compile coverage, `iproute2` build compatibility, route/link/address add/delete/dump tests, malformed netlink fuzzing, 32/64-bit structure checks, multicast notification tests, and kernel selftests for nexthop, rules, and traffic-control operations.

