# Research: sources/linux/net/netfilter/ipvs/ip_vs_sched.c

## Purpose

`ip_vs_sched.c` is the scheduler registry and binding layer for IPVS. It tracks registered scheduler modules, resolves schedulers by name, binds schedulers to services, and provides common scheduler error reporting.

## Important APIs/Data Structures

- `ip_vs_schedulers` is the global scheduler list protected by `ip_vs_sched_mutex`.
- `ip_vs_bind_scheduler()` initializes scheduler-specific service state and publishes `svc->scheduler`.
- `ip_vs_unbind_scheduler()` calls the scheduler's `done_service` hook.
- `ip_vs_scheduler_get()` and `ip_vs_scheduler_put()` resolve scheduler modules and manage module references.
- `register_ip_vs_scheduler()` and `unregister_ip_vs_scheduler()` maintain the global list.
- `ip_vs_scheduler_err()` emits rate-limited service-aware errors.

## Control Flow

Scheduler modules register a static `struct ip_vs_scheduler`. Registration validates the object and name, increments the global IPVS use count, rejects duplicate or already-linked schedulers, and adds the scheduler to the list. Lookup first searches the list and tries to take the scheduler module reference; if not found it requests module `ip_vs_<name>` and searches again. Binding a service invokes `init_service` if present and then publishes the scheduler pointer with RCU assignment.

Unregistration removes the scheduler from the list and decrements the IPVS use count. Unbinding leaves clearing of `svc->scheduler` to the caller but calls scheduler cleanup for per-service data.

## Dependencies

- Uses kernel module references, mutexes, RCU pointer helpers, and module auto-loading.
- Depends on `<net/ip_vs.h>` for service, scheduler, protocol-name, and error macros.
- Integrates with global IPVS module use counting via `ip_vs_use_count_inc()` and `ip_vs_use_count_dec()`.

## Integration Points

- All scheduler modules in this work item call `register_ip_vs_scheduler()` at module init.
- IPVS control-plane code uses `ip_vs_scheduler_get()` when a service is configured with a scheduler name.
- Service teardown and scheduler replacement use bind/unbind helpers to manage scheduler-owned `svc->sched_data`.

## Risks

- The scheduler list is mutex-protected, but bound service pointers are RCU-published; callers must obey the surrounding IPVS RCU discipline.
- A scheduler's `init_service` failure prevents binding and must leave no partial state.
- Duplicate names or registering an already-linked scheduler are rejected, so modules must initialize `n_list` correctly.

## Test/Build Signals

- Core IPVS builds require this registry when schedulers are enabled.
- Runtime logs show `[name] scheduler registered` and unregistered messages.
- Tests should cover module autoload by scheduler name, duplicate registration rejection, bind failure cleanup, and service-specific error formatting for fwmark, IPv4, and IPv6 services.
