# Research: sources/linux/drivers/net/netdevsim/fib.c

## Purpose
This file simulates hardware FIB, rule, and nexthop offload for netdevsim. It tracks IPv4/IPv6 route occupancy against devlink resources, mirrors kernel FIB notifier events into simulator-owned hash tables, marks routes/nexthops as trapped or offload-failed, and exposes debugfs failure knobs for selftests.

## Important APIs/Data Structures
The public API is `nsim_fib_create`, `nsim_fib_destroy`, and `nsim_fib_get_val`. `struct nsim_fib_data` owns notifier blocks, route and nexthop rhashtables, event workqueues, resource counters, locks, devlink pointer, and debugfs fault flags. `struct nsim_fib_rt_key`, `struct nsim_fib4_rt`, and `struct nsim_fib6_rt` model offloaded routes, while `struct nsim_nexthop` tracks nexthop id occupancy and resilient-group state.

## Control Flow
Creation allocates state, creates `fib/` debugfs controls, initializes route and nexthop rhashtables, registers nexthop and FIB notifiers, then registers devlink resource occupancy callbacks. Rule notifications update rule counters synchronously. Route notifications allocate an `nsim_fib_event`, take references on route objects, account resource usage, queue work, and return notifier status. Worker context serializes route hash-table updates under `fib_lock`, performs simulated programming latency, updates route hardware flags, and releases references. Delete preparation decrements occupancy early; if preparation fails it schedules a full route flush.

IPv4 replacement creates or replaces `nsim_fib4_rt` entries keyed by destination, prefix, family, and table id. IPv6 replacement treats sibling multipath routes as one FIB entry with a nexthop list, supports append, and ignores source-specific routes. Nexthop notifications are serialized by `nh_lock`; replace/delete update occupancy, rhashtable state, and hardware flags, while resilient table/bucket replacement can be failed through debugfs.

## Dependencies
The implementation depends on FIB and nexthop notifier APIs, IPv4/IPv6 FIB objects, devlink resource accounting, rhashtable, workqueues, spinlocks, mutexes, debugfs, netlink extack reporting, and route/nexthop hardware flag helpers.

## Integration Points
`nsim_dev` calls `nsim_fib_create` during device setup and destroys it during teardown. Devlink resources consume `nsim_fib_get_val` through occupancy callbacks. Kernel route, rule, and nexthop changes enter through registered notifiers. Tests interact with debugfs files such as `fail_route_offload`, `fail_route_delete`, and `nexthop_bucket_activity`.

## Risks
Accounting happens partly in notifier context and partly in worker context, so error paths must unwind counters exactly once. Queued events hold route references that must be released after worker processing. IPv6 multipath deletion can partially shrink an entry rather than removing it. Notifier registration and inconsistent-dump recovery can race with queued work if flush ordering changes. Fault injection flags intentionally create failures that callers must handle via extack or offload-failed route marks.

## Test/Build Signals
Build coverage needs netdevsim, devlink, FIB notifier, and nexthop support, with IPv6 paths covered when IPv6 is enabled. Runtime signals include devlink resource occupancy changes, route hardware trap/offload-failed flags, debugfs fault injection behavior, resilient nexthop bucket activity updates, notifier unregister cleanup without leaked route list entries, and route delete failure triggering a flush.
