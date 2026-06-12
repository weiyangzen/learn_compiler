# Research: sources/linux/net/core/fib_rules.c

## Purpose
`fib_rules.c` implements generic routing policy rule infrastructure. It manages per-family `fib_rules_ops`, ordered rule lists, rule lookup, netlink add/delete/dump operations, notifier emission, default rules, and netdevice name/index attachment for interface-scoped rules.

## Important APIs/data structures
- `fib_rules_register()` and `fib_rules_unregister()` manage per-net, per-family `struct fib_rules_ops`.
- `fib_default_rule_add()` creates built-in table lookup rules.
- `fib_rules_lookup()` walks ordered rules, evaluates match criteria, handles goto targets, invokes protocol-specific action callbacks, and returns the matched rule through `fib_lookup_arg`.
- `fib_newrule()` and `fib_delrule()` implement RTM_NEWRULE and RTM_DELRULE handling.
- Rule parsing helpers include `fib_nl2rule()`, `fib_nl2rule_rtnl()`, `rule_exists()`, and `rule_find()`.
- Dump/notification helpers include `fib_rules_dump()`, `fib_rules_seq_read()`, `fib_nl_fill_rule()`, `fib_nl_dumprule()`, and `notify_rule_change()`.

## Control flow
Registration copies an ops template, validates required callbacks and rule size, and inserts it into `net->rules_ops` under `rules_mod_lock`. Lookup runs under RCU, testing interface, mark, tunnel ID, l3mdev, UID range, and protocol-specific match callbacks. Goto rules jump to resolved targets; NOP rules are skipped; action callbacks may return `-EAGAIN` to continue. Suppression callbacks can also force continuation after a successful lookup.

Netlink add parses attributes under policy validation, allocates a rule, resolves default priority and interface indices under RTNL, rejects duplicates for exclusive adds, calls protocol configure, emits FIB add notifier, links the rule in preference order, resolves pending goto rules, emits rtnetlink notification, and flushes route cache. Delete parses a selector rule, finds the existing rule, rejects permanent rules, calls protocol delete, unlinks it, repairs goto targets, emits FIB delete notifier and rtnetlink notification, then flushes cache.

Netdevice notifier events attach or detach stored interface names to live ifindexes on register, unregister, and name change. Dump requests either dump one family or iterate all registered ops with module references.

## Dependencies
The file depends on lists, modules, net namespaces, sockets, DSCP helpers, FIB rule headers, IP tunnel metadata, indirect call wrappers, RTNL, generic netlink/rtnetlink message handling, netdevice notifier events, l3mdev helpers, and FIB notifier APIs from `fib_notifier.c`.

## Integration points
Protocol-specific IPv4/IPv6 rule implementations supply `fib_rules_ops` callbacks for match, action, configure, compare, fill, suppress, delete, and cache flushing. Userspace controls rules through rtnetlink RTM_NEWRULE, RTM_DELRULE, and RTM_GETRULE. FIB notifier consumers receive rule add/delete/dump events. Netdevice lifecycle events keep interface-name rules attached to ifindexes when devices appear or disappear.

## Risks
Rule ordering, goto target resolution, and deletion repair are subtle; backward gotos are rejected to avoid loops, but unresolved targets still need tracking. UID range setting is restricted to the network namespace user namespace. Port masks are only valid with single ports, not ranges. RCU and module references protect lookups and dumps, while RTNL protects mutations and device attachment. Missing cache flushes or notifier errors could leave route users or offload consumers stale.

## Test/build signals
Initialization registers rtnetlink handlers and pernet ops, then registers a netdevice notifier through `subsys_initcall(fib_rules_init)`. Exports cover registration, lookup, add/delete, dumps, sequence reads, and default rule addition. Build behavior varies with IPv4/IPv6 multiple-table configs through indirect-call selection. No direct tests are listed in this subset.
