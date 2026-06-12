# Research: sources/linux/include/net/fib_rules.h

## Purpose
`fib_rules.h` defines policy routing rule data structures, rule operation callbacks, lookup arguments, and helper APIs for registering and using FIB rule engines.

## Important APIs/data structures
Key structures are `struct fib_kuid_range`, `fib_rule`, `fib_lookup_arg`, `fib_rules_ops`, and `fib_rule_notifier_info`. Helpers manage rule refs, table selection, table attribute extraction, port range matching/validation/comparison, field-dissection requirements, ops registration, lookup, default rule creation, dump, sequence read, and netlink new/delete rule operations.

## Control flow
Address-family-specific code registers `fib_rules_ops`. Netlink creates/deletes rules, storing match keys such as interfaces, mark, uid, IP protocol, tunnel ID, and port ranges. Lookups iterate rules and call family-specific match/action/suppress callbacks, optionally optimized by indirect-call declarations for IPv4 and IPv6.

## Dependencies
It depends on netdevice constants, fib rule UAPI, refcount/RCU, flow keys, rtnetlink, FIB notifier infrastructure, netlink attributes, and indirect-call wrappers.

## Integration points
It integrates policy routing netlink APIs with IPv4/IPv6 route lookup, l3mdev table handling, FIB notifications, and flow dissection for port/protocol-based rules.

## Risks
Rule lifetime uses refcount plus `kfree_rcu`. Port masks and ranges have nuanced semantics: masked exact matching differs from range matching. `fib_rule_requires_fldissect` avoids loopback but requires packet flow keys for protocol/port rules. Goto rules and unresolved rules require consistent ops state.

## Test/build signals
Build coverage comes from IPv4/IPv6 rule implementations. Runtime tests should cover rule add/delete/dump, priority ordering, table selection with l3mdev, mark/interface/uid/port/protocol matches, goto rules, suppress behavior, and notifier events.
