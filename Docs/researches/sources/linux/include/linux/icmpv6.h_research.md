# Research: sources/linux/include/linux/icmpv6.h

## Purpose
This header provides kernel-internal ICMPv6 helper APIs, conditional send stubs, flow initialization, error conversion, and error-type classification for IPv6 networking code.

## Important APIs/Data Structures
`icmp6_hdr()` returns a `struct icmp6hdr *` at the skb transport header. When IPv6 is enabled, `icmp6_send()`, `icmpv6_send()`, `ip6_err_gen_icmpv6_unreach()`, and `icmpv6_ndo_send()` are available for generating ICMPv6 messages. Always-declared functions include `icmpv6_init()`, `icmpv6_cleanup()`, `icmpv6_err_convert()`, `icmpv6_param_prob_reason()`, and `icmpv6_flow_init()`. `icmpv6_param_prob()` wraps `icmpv6_param_prob_reason()` with a default drop reason, and `icmpv6_is_err()` classifies destination unreachable, packet-too-big, time-exceeded, and parameter-problem messages as errors.

## Control Flow
Packet-processing code validates and positions the skb transport header, obtains the ICMPv6 header, and branches on type. Error generation calls flow through `icmpv6_send()` or NAT-aware `icmpv6_ndo_send()`. If IPv6 support is disabled, send helpers compile to no-ops, allowing shared callers to build without IPv6 behavior.

## Dependencies
The header includes `linux/skbuff.h`, `linux/ipv6.h`, `uapi/linux/icmpv6.h`, and `linux/netdevice.h`. Behavior is controlled by `CONFIG_IPV6` and `CONFIG_NF_NAT`.

## Integration Points
The IPv6 stack, netfilter NAT paths, skb drop-reason reporting, socket error conversion, and route/flow setup integrate through this header. `icmpv6_flow_init()` bridges ICMPv6 generation with IPv6 flow lookup.

## Risks
Callers must validate packet length before using `icmp6_hdr()`. No-op stubs under disabled IPv6 can hide missing functionality unless callers account for configuration. NAT and non-NAT send paths differ in control-block setup, so incorrect use can produce malformed source-address or routing behavior.

## Test/Build Signals
Build signals are successful compilation with IPv6 enabled and disabled, and with NAT enabled and disabled. Runtime signals include ICMPv6 error generation, packet-too-big handling, parameter-problem drop reporting, netfilter NAT ICMPv6 generation, and socket error conversion tests.
