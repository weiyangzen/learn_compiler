# Research: sources/linux/include/linux/async.h

## Purpose
This header declares the kernel asynchronous function-call framework used mainly to improve boot and probe parallelism while preserving synchronization checkpoints.

## Important APIs and Data Structures
`async_cookie_t` is a monotonic cookie type for checkpointing. `async_func_t` is the asynchronous callback signature. `struct async_domain` contains a pending list and a registered flag. `ASYNC_DOMAIN()` creates a global-domain participant; `ASYNC_DOMAIN_EXCLUSIVE()` creates a domain excluded from global synchronization. Scheduling APIs include node/domain variants and inline wrappers `async_schedule()`, `async_schedule_domain()`, `async_schedule_dev()`, and `async_schedule_dev_domain()`. Synchronization APIs include full, domain, cookie, and cookie-domain waits, plus `current_is_async()` and `async_init()`.

## Control Flow
Callers schedule callbacks with optional NUMA node or domain context and receive a cookie. Later synchronization waits for all async work, all work in a domain, or work up to a cookie. Device-specific helpers use `dev_to_node()` and pass the device as callback data.

## Dependencies
It includes `linux/types.h`, `linux/list.h`, `linux/numa.h`, and `linux/device.h`. It depends on list management, device NUMA mapping, and the async core implementation.

## Integration Points
The framework integrates with driver probe, boot-time initialization, firmware loading, and subsystem initialization paths that can run work in parallel but need deterministic barriers before later phases.

## Risks
Callbacks may run concurrently and must protect shared state. Domains that are exclusive can go out of scope only after all pending work completes. Calling synchronization from the wrong context can deadlock if it waits on work that depends on the current path. Device helpers assume the device remains valid for callback duration.

## Test and Build Signals
Build signals include async framework users resolving scheduling and sync symbols. Runtime signals include parallel execution, correct cookie ordering, domain-local waits, global waits respecting registered domains, and no use-after-free in device callback data.
