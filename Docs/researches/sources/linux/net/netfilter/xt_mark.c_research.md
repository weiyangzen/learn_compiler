# Research: sources/linux/net/netfilter/xt_mark.c

## Purpose
`xt_mark.c` implements packet mark operations: the `MARK` target modifies `skb->mark`, and the `mark` match compares `skb->mark`.

## Important APIs/data structures
Target entries consume revisioned MARK target structures with set/mask/xor semantics. The match consumes `struct xt_mark_mtinfo1`. `mark_tg_reg[]` registers target revisions, and `mark_mt_reg` registers the match.

## Control flow
Target execution computes a new packet mark from the configured value and mask/xor operation, writes it to `skb->mark`, and returns `XT_CONTINUE`. Match execution masks and compares `skb->mark` against the configured value and applies inversion. Init registers targets and match with unwind on failure.

## Dependencies
Dependencies include x_tables and skbuff mark metadata.

## Integration points
Aliases include `ipt_mark`, `ip6t_mark`, `ipt_MARK`, `ip6t_MARK`, and `arpt_MARK`. Packet marks feed policy routing, traffic control, connmark save/restore, and other classifiers.

## Risks
Marks are shared cross-subsystem metadata, so masks and rule ordering are critical. Overwriting a mark can affect routing or qdisc behavior outside netfilter.

## Test/build signals
Build requires xtables. Tests should cover set/mask/xor behavior, match masks, inversion, IPv4/IPv6/ARP target aliases, registration failure unwind, and interaction with later consumers of `skb->mark`.
