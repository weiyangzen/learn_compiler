# Research: sources/linux/net/ipv4/netfilter/ipt_REJECT.c

## Purpose
Implements the IPv4 `REJECT` xtables target for filter-table rules. It sends an ICMP unreachable/prohibited response or TCP reset, then drops the original packet.

## Important APIs/Data Structures
Registers `reject_tg_reg`, an `xt_target` named `"REJECT"` for `NFPROTO_IPV4`, table `"filter"`, hooks local-in/forward/local-out, and payload `struct ipt_reject_info`. It calls `nf_send_unreach` and `nf_send_reset`.

## Control Flow
At runtime `reject_tg` switches on `reject->with`, maps iptables reject reasons to ICMP codes, sends a TCP reset for `IPT_TCP_RESET`, ignores unsupported echo-reply, and returns `NF_DROP`. `reject_tg_check` rejects `IPT_ICMP_ECHOREPLY` and ensures `IPT_TCP_RESET` appears only on a positive TCP rule.

## Dependencies
Depends on x_tables, IPv4/ICMP/TCP headers, `net/netfilter/ipv4/nf_reject.h`, optional bridge netfilter include, and `NF_REJECT_IPV4` selected by Kconfig.

## Integration Points
Resolved by `ip_tables.c` as a target extension for the legacy filter table and can also be selected for nft compatibility. It uses netfilter hook context to choose correct response behavior.

## Risks
TCP reset generation for non-TCP packets would be invalid, so checkentry validation is critical. Reject responses must not create routing or bridge-netfilter side effects. Locally generated reject packets interact with route recalculation helpers elsewhere in IPv4 netfilter.

## Test/Build Signals
Tests should confirm each ICMP reject type emits the expected code, TCP reset rules require TCP protocol matches, unsupported echo-reply is rejected, and the original packet verdict is always drop.
