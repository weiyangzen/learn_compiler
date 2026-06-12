# Research: sources/linux/kernel/scftorture.c

## Purpose
`scftorture.c` is a torture-test module for the `smp_call_function()` family and related reschedule IPI behavior. It creates worker kthreads that randomly invoke single-CPU, many-CPU, all-CPU, wait, no-wait, and RPC-like call patterns while collecting ordering, allocation, CPU-targeting, hotplug, and progress statistics.

## Important APIs and Data Structures
- Module parameters control holdoff, wait lengths, thread count, CPU hotplug, shutdown, stat interval, stutter, locking mode, verbosity, and per-primitive weights.
- `struct scf_statistics` records per-worker counters.
- `struct scf_selector` stores weighted primitive selection state.
- `struct scf_check` carries memory-ordering flags, target CPU, wait/RPC mode, completion, and llist node for deferred freeing.
- Global state includes `scf_stats_p`, `scf_torture_stats_task`, per-CPU `scf_invoked_count`, per-CPU `scf_free_pool`, atomic error counters, and `scfdone`.
- Core functions include `scftorture_invoke_one()`, `scf_handler()`, `scf_handler_1()`, `scftorture_invoker()`, `scf_torture_stats_print()`, `scf_torture_init()`, and `scf_torture_cleanup()`.

## Control Flow
Initialization validates and normalizes primitive weights. If all explicit weights are disabled, it reports `-EINVAL`. It then populates `scf_sel_array`, optionally starts torture CPU hotplug, shutdown, and stutter helpers, allocates per-thread stats, launches invoker kthreads, and optionally launches a stats thread.

Each invoker binds itself to a target CPU, waits for all invokers to start, repeatedly drains its CPU's no-wait free list, chooses a primitive by weighted random selection, executes one invocation, handles target CPU offline waits, yields, and participates in stutter control until torture stop is requested.

`scftorture_invoke_one()` optionally allocates an `scf_check`, then protects CPU topology either with `cpus_read_lock()` or `preempt_disable()`. It dispatches one selected primitive: `resched_cpu()`, `smp_call_function_single()`, `smp_call_function_single()` plus a completion for RPC-like no-wait behavior, `smp_call_function_many()`, or `smp_call_function()`. Wait cases verify that the handler set `scfc_out`; no-wait cases free `scf_check` later from per-CPU llist cleanup.

Handlers increment per-CPU invocation counts, verify memory-ordering input state, optionally spin or delay to stress long handler runtimes, set output state for waiters, complete RPC calls, or enqueue no-wait state for later freeing. The CPU-specific handler verifies execution on the requested CPU.

Cleanup marks the test done, stops worker and stats kthreads, sends a final synchronous call-function cleanup handler, prints final stats, frees stats and pending `scf_check` entries, and reports success, failure, or hotplug-lock failure.

## Dependencies
The module depends on SMP call-function APIs, CPU hotplug state, kthreads, completions, llist, per-CPU data, atomic counters, torture framework helpers, scheduler APIs, module parameters, delay primitives, and optional built-in access to `resched_cpu()`.

## Integration Points
It integrates with the kernel torture framework via `torture_param`, `torture_init_begin/end`, `torture_create_kthread`, stutter, shutdown, and on/off CPU hotplug helpers. It registers as a module through `module_init()` and `module_exit()`. It exercises scheduler and SMP IPI paths indirectly through high-rate randomized invocations.

## Risks
This test intentionally stresses races, memory ordering, allocation failure paths, CPU hotplug windows, and long IPI handlers. No-wait calls require deferred freeing to avoid use-after-free. RPC-like calls temporarily drop the topology/preemption guard while waiting for completion, then reacquire it. Long waits can create severe latency. When built as a module, `resched_cpu()` testing is ignored because that primitive is only used for built-in tests.

## Test and Build Signals
Runtime output is prefixed with `scftorture:` and periodically prints aggregate invocation and error counters. Nonzero `ste`, `stnmie`, or `stnmoe` indicate CPU targeting or memory-ordering failures; allocation failures are reported separately and treated specially under KASAN. Final module parameter output labels the run as success, failure, or hotplug-lock failure. Build behavior differs for built-in versus module mode, especially shutdown defaults and `resched_cpu()` coverage.
