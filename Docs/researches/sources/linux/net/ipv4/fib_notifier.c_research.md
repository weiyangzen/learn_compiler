# Research: sources/linux/net/ipv4/fib_notifier.c

## Purpose

`fib_notifier.c` adapts the generic FIB notifier framework to IPv4. It stamps notifier events with `AF_INET`, tracks an IPv4 FIB sequence counter, and registers per-network-namespace notifier operations so subscribers can dump and monitor IPv4 routes and rules.

## Important APIs/Data Structures

- `call_fib4_notifier()` invokes a single notifier block after setting `info->family = AF_INET`.
- `call_fib4_notifiers()` broadcasts an IPv4 FIB event for a namespace, requires RTNL, increments `net->ipv4.fib_seq`, and delegates to the generic notifier fanout.
- `fib4_seq_read()` returns the IPv4 route sequence plus the IPv4 rules sequence from `fib4_rules_seq_read()`.
- `fib4_dump()` first dumps IPv4 rules with `fib4_rules_dump()` and then dumps route state through `fib_notify()`.
- `fib4_notifier_ops_template` supplies `.family`, `.fib_seq_read`, `.fib_dump`, and module ownership to the generic notifier registration API.
- `fib4_notifier_init()` and `fib4_notifier_exit()` register/unregister namespace-local notifier ops.

## Control Flow

Initialization zeroes `net->ipv4.fib_seq`, registers `fib4_notifier_ops_template`, and stores the returned ops pointer in `net->ipv4.notifier_ops`. On route or nexthop changes, callers use `call_fib4_notifiers()`, which increments the sequence before notifying subscribers. Dump requests call `fib4_dump()`, which emits policy rules before route entries so listeners can reconstruct IPv4 routing state. Exit unregisters the stored notifier ops.

## Dependencies

The file depends on generic rtnetlink/notifier infrastructure, `struct net` IPv4 namespace fields, generic FIB notifier APIs, and IPv4 FIB rule/route dump helpers. It assumes `call_fib4_notifiers()` is called under RTNL and pairs its `WRITE_ONCE()` sequence update with `READ_ONCE()` in `fib4_seq_read()`.

## Integration Points

`fib_frontend.c` calls `fib4_notifier_init()` and `fib4_notifier_exit()` during per-net FIB setup/teardown. `fib_semantics.c` uses `call_fib4_notifiers()` for nexthop add/delete events. The generic FIB notifier core calls back into `fib4_seq_read()` and `fib4_dump()` for subscriber consistency checks and initial state replay.

## Risks

Sequence accounting must include both route and rule changes; omitting `fib4_rules_seq_read()` would let listeners miss rule-only changes. The route/rule dump ordering is part of reconstruction behavior. Missing RTNL around `call_fib4_notifiers()` would violate the asserted synchronization model and could expose inconsistent FIB snapshots.

## Test/Build Signals

Build signals are IPv4 FIB notifier compilation and symbol resolution against generic FIB notifier APIs. Runtime signals include successful registration during net namespace creation, clean namespace teardown, notifier clients receiving route/nexthop events with family `AF_INET`, and sequence changes when IPv4 routes or rules are modified.
