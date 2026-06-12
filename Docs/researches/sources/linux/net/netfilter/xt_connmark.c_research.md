# Research: sources/linux/net/netfilter/xt_connmark.c

## Purpose
`xt_connmark.c` implements the xtables `CONNMARK` target and `connmark` match. It copies, restores, sets, masks, and optionally shifts marks between `skb->mark` and `struct nf_conn::mark`, allowing iptables/ip6tables rules to persist packet classification state on the connection.

## Important APIs/data structures
The target consumes `struct xt_connmark_tginfo1` and `struct xt_connmark_tginfo2`; revision 2 adds `shift_dir` and `shift_bits`. The match consumes `struct xt_connmark_mtinfo1`. The core helpers are `connmark_tg_shift()`, `connmark_tg()`, `connmark_tg_v2()`, and `connmark_mt()`. Registration is split between `connmark_tg_reg[]` for `CONNMARK` and `connmark_mt_reg` for `connmark`.

## Control flow
Rule insertion calls `connmark_tg_check()` or `connmark_mt_check()`, which pins connection tracking for the rule namespace/family. Packet target execution retrieves the current conntrack entry with `nf_ct_get()`, computes the new connection or packet mark according to set/save/restore mode, and emits `IPCT_MARK` events when the conntrack mark changes. Match execution reads the conntrack mark, applies a mask, compares with the configured value, and XORs the configured inversion flag.

## Dependencies
This file depends on x_tables, `nf_conntrack`, and `nf_conntrack_ecache`. IPv6 target registrations are conditional on `CONFIG_IP6_NF_IPTABLES`.

## Integration points
It integrates with iptables/ip6tables modules under aliases `ipt_CONNMARK`, `ip6t_CONNMARK`, `ipt_connmark`, and `ip6t_connmark`. It also coordinates with conntrack event delivery so mark changes are visible to listeners.

## Risks
Rules silently continue when a packet lacks conntrack state, so callers must ensure conntrack is active where marks matter. Mark update logic uses XOR after masking, which must match userspace expectations exactly. Any future change to mark width or conntrack lifetime rules would affect this module.

## Test/build signals
Build requires netfilter xtables and conntrack support. Useful signals are module load/unload, insertion of revision 1 and 2 `CONNMARK` rules, conntrack namespace get/put balance, and packet tests covering set/save/restore, masks, shifts, inversion, and packets without conntrack.
