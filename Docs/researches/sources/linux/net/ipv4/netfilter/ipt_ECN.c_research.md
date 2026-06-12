# Research: sources/linux/net/ipv4/netfilter/ipt_ECN.c

## Purpose
Implements the IPv4 `ECN` xtables target for modifying IP ECN codepoints and TCP ECE/CWR bits, intended for use in the mangle table.

## Important APIs/Data Structures
Registers `ecn_tg_reg`, an `xt_target` named `"ECN"` for `NFPROTO_IPV4`, table `"mangle"`, with payload `struct ipt_ECN_info`. Key operations are `IPT_ECN_OP_SET_IP`, `IPT_ECN_OP_SET_ECE`, and `IPT_ECN_OP_SET_CWR`.

## Control Flow
The target checks requested operations, rewrites the IPv4 TOS ECN bits via `set_ect_ip`, updates the IP header checksum, and if TCP flag operations are requested on a TCP packet, fetches and makes the TCP header writable before adjusting ECE/CWR and fixing the TCP checksum. The checker rejects unknown operation bits, invalid IP ECN values, and TCP flag changes on rules that are not positively constrained to TCP.

## Dependencies
Depends on iptables/x_tables headers, IPv4 and TCP header helpers, skb writeability checks, and checksum update helpers `csum_replace2` and `inet_proto_csum_replace2`.

## Integration Points
Resolved by `ip_tables.c` as a target extension and normally installed in `iptable_mangle.c` tables. Kconfig builds it through `CONFIG_IP_NF_TARGET_ECN`.

## Risks
Header mutation must only occur after ensuring writeability; otherwise cloned or non-linear skb data can be corrupted. TCP checksum adjustment depends on preserving the old flags word. Checkentry must keep TCP operations from being applied to non-TCP rule contexts because the runtime target only conditionally sees protocol state.

## Test/Build Signals
Runtime tests should apply mangle rules that set IP ECN, clear/set TCP ECE/CWR, verify checksum correctness, confirm non-TCP TCP-operation rules are rejected, and confirm truncated TCP headers drop rather than being modified.
