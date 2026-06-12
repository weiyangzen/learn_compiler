# Research: sources/linux/kernel/async.c

## Purpose

`async.c` implements asynchronous function scheduling used primarily to shorten boot by running independent initialization work in parallel while preserving ordering through sequence cookies and synchronization points.

## Important APIs and Data Structures

- `struct async_entry` stores domain/global list nodes, work item, cookie, callback, callback data, and domain pointer.
- `async_schedule_node_domain()` schedules a function in a specified async domain and NUMA node.
- `async_schedule_node()` schedules in the default domain.
- `async_schedule_dev_nocall()` schedules device-associated async work without synchronous fallback.
- `async_synchronize_cookie_domain()`, `async_synchronize_cookie()`, `async_synchronize_full_domain()`, and `async_synchronize_full()` wait for prior async work by cookie/domain.
- `current_is_async()` detects whether the current task is executing an async work item.
- `async_init()` creates the dedicated unbound workqueue and raises its minimum active level.

Global state includes `next_cookie`, `async_global_pending`, `async_dfl_domain`, `async_lock`, `async_wq`, `async_done`, and `entry_count`.

## Control Flow

Scheduling allocates an `async_entry`, assigns a monotonically increasing cookie under `async_lock`, appends it to the domain pending list and optionally the global pending list, increments `entry_count`, and queues the work on `async_wq`. If allocation fails or more than `MAX_WORK` entries are pending, `async_schedule_node_domain()` runs the function synchronously after still allocating a cookie.

Execution occurs in `async_run_entry_fn()`: the callback receives its data and cookie, debug timing is logged, the entry is removed from pending lists under the spinlock, memory is freed, `entry_count` is decremented, and waiters on `async_done` are woken. Synchronization waits until `lowest_in_progress(domain)` is greater than or equal to the requested cookie.

## Dependencies

The implementation depends on workqueues, wait queues, spinlocks, atomic counters, ktime, NUMA workqueue placement, device NUMA helpers, and workqueue internals for `current_is_async()`.

## Integration Points

Boot and driver initialization code can schedule asynchronous probes or discovery tasks and call synchronization APIs before publishing globally ordered state. The exported symbols are available to other kernel code. Device users can use `async_schedule_dev_nocall()` when they want scheduling failure reported rather than automatic synchronous execution.

## Risks

Callbacks must explicitly synchronize before externally visible operations that depend on prior async work. Excess pending work or allocation failure changes execution from asynchronous to synchronous for `async_schedule_node_domain()`, which can affect latency. Domains that are not registered in the global pending list are not covered by global synchronization. Cookie wrap is theoretically bounded by `ULLONG_MAX` and treated as effectively infinite for full waits.

## Test and Build Signals

The file is always built through `obj-y`. Runtime signals include successful boot with async initcalls/probes, no hangs in `async_synchronize_full()`, correct ordering of cookie-protected registrations, and workqueue activity under `async` with no pending-list leaks.
