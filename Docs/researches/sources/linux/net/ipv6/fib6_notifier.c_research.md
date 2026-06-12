# Research: sources/linux/net/ipv6/fib6_notifier.c

## Purpose
`fib6_notifier.c` bridges IPv6 FIB/rules events into the generic FIB notifier framework. It tags events as AF_INET6, reports the combined IPv6 FIB sequence number, and dumps rules followed by route tables for subscribers.

## Important APIs/data structures
Public functions are `call_fib6_notifier()`, `call_fib6_notifiers()`, `fib6_notifier_init()`, and `fib6_notifier_exit()`. The central registration template is `fib6_notifier_ops_template`, a `struct fib_notifier_ops` with `fib_seq_read` and `fib_dump` callbacks.

## Control flow
Call helpers set `info->family = AF_INET6` before delegating to generic notifier dispatch. Per-net init registers IPv6 notifier ops with `fib_notifier_ops_register()` and stores the returned pointer in `net->ipv6.notifier_ops`. Dumps first call `fib6_rules_dump()` and then `fib6_tables_dump()`. Per-net exit unregisters the stored ops.

## Dependencies
Dependencies include the generic fib notifier framework, IPv6 net namespace state, IPv6 FIB table dump/sequence helpers, and IPv6 rules dump/sequence helpers.

## Integration points
IPv6 route/rule change producers use `call_fib6_notifier*()` to notify listeners. Consumers that register for FIB notifications receive AF_INET6-scoped dumps and event updates through this ops object.

## Risks
The sequence number is the sum of table and rule sequences, so wraparound or independent increments can coalesce conceptually different changes. Dump order matters for listeners that need rules before tables to reconstruct policy routing.

## Test/build signals
Build signals are successful per-net `fib_notifier_ops_register()` and clean unregister on namespace exit. Tests should verify AF_INET6 tagging, rules-before-tables dumps, notifier sequence changes after route/rule updates, and namespace isolation.
