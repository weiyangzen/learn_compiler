# Research: sources/linux/net/ipv4/fib_rules.c

## Purpose

`fib_rules.c` implements IPv4 policy routing rules on top of the generic fib-rules framework. It defines IPv4-specific rule match fields, connects rule actions to FIB table lookups, parses and serializes IPv4 rule netlink attributes, initializes the default local/main/default rule chain, and tracks whether custom rules require deeper packet flow dissection.

## Important APIs/Data Structures

- `struct fib4_rule` embeds `struct fib_rule` and adds IPv4 source/destination prefix selectors, DSCP/TOS selector state, masks, and optional traffic class id.
- `__fib_lookup()` is the exported IPv4 rules lookup entry. It updates l3mdev flow context, calls `fib_rules_lookup()`, maps `-ESRCH` to `-ENETUNREACH`, and propagates classid metadata when enabled.
- `fib4_rule_action()` executes a matching rule by resolving the target table and calling `fib_table_lookup()`, or returns errors for unreachable/prohibit/blackhole actions.
- `fib4_rule_match()` checks source/destination masks, DSCP or legacy TOS behavior, IP protocol, and source/destination port ranges.
- `fib4_rule_configure()`, `fib4_rule_delete()`, `fib4_rule_compare()`, `fib4_rule_fill()`, and `fib4_rule_nlmsg_payload()` implement IPv4-specific netlink rule lifecycle hooks.
- `fib4_rules_ops_template` registers the IPv4 rule family callbacks and `RTNLGRP_IPV4_RULE` notification group.

## Control Flow

Per-net initialization registers `fib4_rules_ops_template`, adds default rules for local, main, and default tables, and stores the ops pointer in `net->ipv4.rules_ops`. Lookup calls start in `__fib_lookup()`, which hands `flowi4` to the generic rule walker. For each matching rule, `fib4_rule_action()` either returns an action error or performs a table lookup. Suppression can reject a table result based on minimum prefix length or forbidden interface group, allowing the walker to continue.

Rule creation validates unsupported IPv6 flow-label attributes, DSCP/TOS constraints, and DSCP masks, then calls `fib_unmerge()` to split merged local/main tables before custom policy changes. If a table is unspecified for a table action, the code allocates an empty table id. It stores source/destination prefixes and marks `fib_has_custom_rules`. Rule deletion also unmerges and updates flow-dissect accounting. Exit unregisters the rules ops, which also removes rules.

## Dependencies

The file depends on generic fib-rules infrastructure, IPv4 FIB tables and lookup, DSCP helpers, l3mdev flow handling, nexthop/table allocation, route cache flushing, and optional classid support. It also uses netlink rule attributes such as `FRA_SRC`, `FRA_DST`, `FRA_DSCP`, `FRA_DSCP_MASK`, `FRA_FLOW`, protocol, and port ranges handled by the generic layer.

## Integration Points

`fib_frontend.c` initializes and exits these rules through `fib4_rules_init()`/`fib4_rules_exit()` when `CONFIG_IP_MULTIPLE_TABLES` is enabled, and route validation paths call `fib4_has_custom_rules()` indirectly through IPv4 state. `fib_notifier.c` includes rule dumps and sequence numbers in IPv4 FIB notifier state. `fib_table_lookup()` performs the actual route table search after a rule selects a table.

## Risks

The TOS/DSCP compatibility rules are subtle: DSCP selectors match the full DSCP field with a mask, while legacy TOS selectors preserve older masked behavior. Failing to call `fib_unmerge()` before custom rules can corrupt assumptions about local and main table separation. Suppression must release `fib_info` references unless `FIB_LOOKUP_NOREF` is set. The `fib_rules_require_fldissect` counter must stay balanced on configure/delete or route validation may parse packet flow keys unnecessarily or insufficiently.

## Test/Build Signals

Build signals include IPv4 policy routing with and without `CONFIG_IP_ROUTE_CLASSID` and multipletable support. Runtime signals include `ip rule add/del/show` for source/destination prefixes, DSCP and DSCP mask selectors, legacy TOS selectors, port/protocol selectors, unreachable/prohibit/blackhole actions, table allocation for unspecified tables, l3mdev/VRF lookups, rule suppression, and route cache flushing after rule changes.
