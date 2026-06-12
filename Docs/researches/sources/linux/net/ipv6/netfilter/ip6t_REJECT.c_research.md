# Research: sources/linux/net/ipv6/netfilter/ip6t_REJECT.c

## Purpose
`ip6t_REJECT.c` implements the IPv6 legacy xtables `REJECT` target for the filter table. It drops packets after optionally sending an ICMPv6 unreachable/error or TCP reset.

## Important APIs/Data Structures
The module registers one `struct xt_target` named `REJECT`. Rule data is `struct ip6t_reject_info`, whose `with` field selects rejection mode. It calls `nf_send_unreach6` and `nf_send_reset6` from the IPv6 reject helper layer.

## Control Flow
At packet time `reject_tg6` switches on the configured rejection mode, sends the matching ICMPv6 code or TCP reset, and always returns `NF_DROP`. Checkentry rejects unsupported ECHOREPLY and verifies TCP reset rules are constrained to non-inverted TCP protocol matches.

## Dependencies
Dependencies include xtables, IPv6 filter table hooks, ICMPv6 constants, `ip6t_REJECT.h`, and shared `nf_reject_ipv6` helpers selected by Kconfig.

## Integration Points
The target is valid only in the `filter` table on `LOCAL_IN`, `FORWARD`, and `LOCAL_OUT`. It is built by `CONFIG_IP6_NF_TARGET_REJECT` and depends on `IP6_NF_FILTER` or nft compatibility.

## Risks
Misconfigured TCP reset rules are blocked at insertion, but rejection behavior still exposes policy to peers by sending explicit errors. The target must avoid generating invalid replies for unsupported modes, hence ECHOREPLY is rejected.

## Test/Build Signals
Build signals include `ip6t_REJECT.o` and `NF_REJECT_IPV6`. Runtime signals include rule insertion failure for non-TCP `--reject-with tcp-reset`, emitted ICMPv6 or reset packets for supported modes, and final packet verdict `NF_DROP`.
