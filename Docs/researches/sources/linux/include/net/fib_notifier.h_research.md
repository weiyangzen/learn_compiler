# Research: sources/linux/include/net/fib_notifier.h

## Purpose
`fib_notifier.h` defines notifier infrastructure for FIB, rule, nexthop, and multicast VIF events.

## Important APIs/data structures
Important structures are `struct fib_notifier_info` and `struct fib_notifier_ops`. `enum fib_event_type` covers entry add/replace/append/delete, rule add/delete, nexthop add/delete, and VIF add/delete. APIs include `call_fib_notifier`, `call_fib_notifiers`, `register_fib_notifier`, `unregister_fib_notifier`, `fib_notifier_ops_register`, and `fib_notifier_ops_unregister`.

## Control flow
Protocol families register notifier ops with dump and sequence callbacks. Clients register notifier blocks per net namespace. FIB/rule/nexthop code calls notifiers for incremental events, and registration can trigger dumps so listeners can synchronize state.

## Dependencies
It depends on notifier blocks, net namespaces, modules, netlink extack, list/RCU handling, and address family identifiers.

## Integration points
It integrates routing table changes with listeners such as switchdev/offload drivers, monitoring code, and FIB rule notification paths.

## Risks
Listeners need consistent initial dumps plus event sequencing to avoid missed route state. Module ownership and RCU unregister must protect ops lifetime. Extack reporting is part of registration/dump failure handling.

## Test/build signals
Build coverage comes from IPv4/IPv6 FIB notifier providers and consumers. Runtime tests should cover notifier registration with dump, route/rule/nexthop event delivery, unregister, and sequence changes.
