# Research: sources/linux/net/core/fib_notifier.c

## Purpose
`fib_notifier.c` provides per-network-namespace FIB notifier infrastructure. It lets FIB implementations register dump/sequence providers and lets clients register notifier blocks after receiving a consistent initial dump of current FIB state.

## Important APIs/data structures
- `struct fib_notifier_net` stores a list of `fib_notifier_ops` and an `atomic_notifier_head` chain for each net namespace.
- Public notifier APIs include `call_fib_notifier()`, `call_fib_notifiers()`, `register_fib_notifier()`, and `unregister_fib_notifier()`.
- Provider APIs include `fib_notifier_ops_register()` and `fib_notifier_ops_unregister()`.
- Internal helpers `fib_seq_sum()`, `fib_net_dump()`, and `fib_dump_is_consistent()` implement consistent dump registration.

## Control flow
Provider ops are copied from a template and inserted into the per-net ops list if no provider with the same address family exists. A notifier client registration retries up to five times: read aggregate FIB sequence, dump all provider state to the notifier block, register the notifier, then compare the aggregate sequence again. If the sequence changed during the dump, the notifier is unregistered, an optional cleanup callback is invoked, and the process retries.

## Dependencies
The file depends on RTNL-related headers, notifier chains, RCU, modules, pernet generic storage, net namespaces, and `net/fib_notifier.h`. It uses module references around provider callbacks to avoid calling unloaded code.

## Integration points
FIB rule code in `fib_rules.c` emits rule notifications through `call_fib_notifiers()`. Protocol FIB implementations register `fib_notifier_ops` that provide `fib_seq_read()` and `fib_dump()` callbacks. Consumers such as offload or monitoring code can register notifier blocks and receive a consistent state baseline before live events.

## Risks
Consistency depends on providers incrementing their sequence values on every relevant change. Registration can fail with `-EBUSY` if concurrent churn prevents a stable dump after five tries. Provider callbacks run under RCU with module references, so callback implementations must obey those constraints.

## Test/build signals
The infrastructure registers pernet storage through `subsys_initcall(fib_notifier_init)`. Exported symbols expose client and provider APIs. There is no direct test in the listed subset.
