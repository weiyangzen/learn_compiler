# Research: sources/linux/kernel/tracepoint.c

## Purpose

`tracepoint.c` implements core tracepoint probe registration, unregistration, static key/static call transitions, module tracepoint discovery, notifier support, and syscall tracepoint enablement.

## Important APIs/Data Structures

- `tracepoint_probe_register_prio_may_exist()`, `tracepoint_probe_register_prio()`, `tracepoint_probe_register()`, and `tracepoint_probe_unregister()` are the exported probe management APIs.
- `struct tp_probes` wraps RCU-freed arrays of `struct tracepoint_func`.
- `enum tp_func_state` classifies zero, one, two, or many callbacks for optimized transitions.
- `tracepoint_srcu` protects non-faultable tracepoint callback arrays, while faultable tracepoints use tasks-trace RCU.
- Module APIs include `register_tracepoint_module_notifier()`, `unregister_tracepoint_module_notifier()`, `for_each_module_tracepoint()`, and `for_each_kernel_tracepoint()`.

## Control Flow

Registration takes `tracepoints_mutex`, optionally calls a tracepoint-specific `regfunc`, builds a new priority-ordered function array, updates static calls/static branches according to the callback count transition, publishes the array with RCU assignment, and releases the old array after the appropriate grace period. Unregistration mirrors this by removing or stubbing callbacks, disabling static branches when the last callback is removed, and performing transition synchronization where direct static calls could otherwise observe stale data.

Module notifiers add modules with tracepoints to a local list, call registered tracepoint-module notifiers on coming/going events, and warn if module tracepoints still have registered functions during teardown. Syscall tracepoint hooks set or clear `SYSCALL_TRACEPOINT` work on all threads when the first syscall tracepoint is enabled or the last is disabled.

## Dependencies

The file depends on module notifiers, RCU/SRCU, static keys, static calls, task iteration, tracepoint definitions, slab allocation, and scheduler signal/task helpers.

## Integration Points

Trace event subsystems register callbacks through these APIs. Modules expose tracepoints through module metadata and receive coming/going notifications. Syscall tracing integrates through `syscall_regfunc()` and `syscall_unregfunc()`.

## Risks

The most sensitive area is callback array replacement across 1-to-0-to-1 and many-to-one transitions, where stale static-call data would be unsafe without the recorded RCU/SRCU synchronization. Failed allocation during removal leaves stub callbacks in place. Module clients must unregister probes before module unload.

## Test/Build Signals

Build with and without `CONFIG_MODULES` and `CONFIG_HAVE_SYSCALL_TRACEPOINTS`. Runtime checks include duplicate registration errors, priority ordering, module load/unload notifier behavior, syscall tracepoint refcount transitions, and stress registering/unregistering tracepoint callbacks while tracepoints fire.
