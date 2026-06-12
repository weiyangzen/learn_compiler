# Research: sources/linux/include/uapi/linux/lwtunnel.h

## Purpose
This header defines lightweight tunnel netlink attribute namespaces for route encapsulation, including MPLS, IP/IP6, ILA, Segment Routing, BPF, RPL, IOAM6, and XFRM.

## Important APIs/data structures
- `enum lwtunnel_encap_types` selects the outer lightweight tunnel encapsulation type.
- `enum lwtunnel_ip_t` and `enum lwtunnel_ip6_t` define IPv4/IPv6 tunnel attributes such as ID, destination, source, TTL/hoplimit, TOS/traffic class, flags, padding, and options.
- Nested option enums define Geneve, VXLAN GBP, and ERSPAN option attributes.
- BPF enums define program fd/name attributes and attach points for input, output, and transmit, plus `LWT_BPF_MAX_HEADROOM`.
- XFRM enum values define interface ID and link attributes.

## Control flow
Userspace configures routes with netlink attributes. The route selects an encapsulation type, then supplies the matching nested attributes for IP/IP6 options, BPF programs, or XFRM linkage. Kernel route output/input paths apply the configured lightweight tunnel action.

## Dependencies
The header depends on `linux/types.h` for UAPI integer types, though most content is enum constants.

## Integration points
It integrates with rtnetlink route configuration, iproute2 `encap` syntax, BPF program loading/attachment, Segment Routing and IOAM6 route handling, overlay tunnel metadata, and XFRM interfaces.

## Risks
Attribute IDs are ABI and must only grow by appending before sentinels. Each encapsulation type has different required nested attributes, so userspace must match kernel policy. BPF headroom requests above `LWT_BPF_MAX_HEADROOM` are invalid. Nested options require precise netlink encoding.

## Test/build signals
Signals include rtnetlink policy tests, iproute2 route-add/dump round trips for each encap type, BPF LWT attach tests, and netlink max-constant regression checks.
