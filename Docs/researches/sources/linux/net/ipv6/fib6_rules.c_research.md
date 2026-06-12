# Research: sources/linux/net/ipv6/fib6_rules.c

## Purpose
`fib6_rules.c` implements IPv6 routing policy rules. It matches flows on destination/source prefixes, DSCP/TOS, flow label, protocol, ports, l3mdev, and generic fib rule fields, then selects IPv6 routing tables or returns unreachable/prohibit/blackhole results.

## Important APIs/data structures
`struct fib6_rule` extends `struct fib_rule` with IPv6 source/destination `rt6key`, flow-label selector/mask, DSCP selector/mask, and a `dscp_full` mode bit. Important APIs include `fib6_lookup()`, `fib6_rule_lookup()`, `fib6_rules_dump()`, `fib6_rules_seq_read()`, and `fib6_rule_default()`. `fib6_rules_ops_template` wires IPv6 callbacks into fib-rules core.

## Control flow
Lookup fast-paths directly through local and main tables when no custom rules exist. With custom rules, `fib_rules_lookup()` invokes IPv6 match/action callbacks, optionally updates l3mdev flow fields, selects a table, performs table lookup, applies source-address requirements, and honors suppress rules. Netlink configure parses rule attributes, validates DSCP and flow-label masks, creates target tables, records source/destination prefixes, and updates per-net custom-rule/fldissect flags.

## Dependencies
The file depends on fib rules core, IPv6 FIB tables, route lookup helpers, netlink attributes, DSCP helpers, l3mdev flow updates, per-net IPv6 state, and rtnl locking during namespace batch exit.

## Integration points
IPv6 route lookup, policy lookup, FIB notifier dumps, netlink rule management, and nft fib IPv6 module exports all use this code. It registers per-net rules ops and installs default local and main rules.

## Risks
Rule matching can trigger flow dissector requirements, so counters must remain balanced on delete. DSCP/TOS compatibility and flow-label masks reject invalid netlink combinations. Source-address discovery can return `-EAGAIN`, causing fallback to later rules/tables.

## Test/build signals
Build signals are `register_pernet_subsys()` and default rule creation for local and main tables. Tests should cover no-custom fast path, custom rule matching on prefixes/DSCP/flowlabel/ports/proto, suppress prefix/interface group behavior, unreachable/prohibit/blackhole actions, netlink dump/fill/compare, and namespace cleanup.
