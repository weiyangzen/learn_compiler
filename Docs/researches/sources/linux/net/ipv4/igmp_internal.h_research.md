# Research: sources/linux/net/ipv4/igmp_internal.h

## Purpose
`igmp_internal.h` provides a small internal interface shared around IPv4 multicast address reporting. It defines the argument bundle used to serialize multicast address netlink messages and declares the serializer implemented in `igmp.c`.

## Important APIs and Data Structures
- `struct inet_fill_args` carries netlink message metadata: port ID, sequence, event type, flags, net namespace ID, and interface index.
- `inet_fill_ifmcaddr(struct sk_buff *skb, struct net_device *dev, const struct ip_mc_list *im, struct inet_fill_args *args)` fills a netlink multicast-address notification or dump entry.

## Control Flow
The header contains no executable control flow. It is included by `igmp.c`, where `inet_fill_ifmcaddr()` constructs `ifaddrmsg`, `IFA_MULTICAST`, and `IFA_CACHEINFO` netlink attributes for an IPv4 multicast membership.

## Dependencies
- The declaration depends on kernel networking types: `struct sk_buff`, `struct net_device`, and `struct ip_mc_list`.
- Consumers are expected to include this from IPv4 multicast implementation code rather than user-facing APIs.

## Integration Points
- `igmp.c` uses `struct inet_fill_args` in `inet_ifmcaddr_notify()` and implements the declared fill helper.
- The shape mirrors other rtnetlink fill helpers, allowing multicast address notifications to use standard netlink metadata fields.

## Risks
- Because this is an internal header, changing `struct inet_fill_args` requires updating all callers that initialize or consume those fields.
- The declared function serializes kernel multicast membership state into rtnetlink messages; signature changes ripple into notification and dump paths.

## Test and Build Signals
- Compile coverage verifies the declaration matches the `igmp.c` implementation.
- Runtime validation is indirect: joining/leaving multicast groups should produce correct `RTM_NEWMULTICAST` and `RTM_DELMULTICAST` notifications using this fill contract.
