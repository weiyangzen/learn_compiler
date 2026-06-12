# Research: sources/linux/kernel/rcu/rcuscale.c

## Purpose

`rcuscale.c` implements the RCU scalability/performance test module. It measures grace-period throughput/latency for multiple RCU flavors and can also run `kfree_rcu()` scalability tests.

## Important APIs and Data Structures

- Module/torture parameters include `scale_type`, `gp_async`, `gp_async_max`, `gp_exp`, `holdoff`, `minruntime`, `nreaders`, `nwriters`, `shutdown_secs`, writer holdoffs, and `kfree_rcu_test` options.
- `struct rcu_scale_ops` abstracts flavor-specific read lock/unlock, GP sequence, async/sync/expedited GP APIs, barriers, stats, and GP kthread lookup.
- Supported operations include regular RCU, static SRCU, dynamically initialized SRCU, and conditional Tasks RCU variants.
- `struct writer_mblock` and `struct writer_freelist` implement fixed per-writer async callback storage.
- Main worker functions are `rcu_scale_reader()`, `rcu_scale_writer()`, `kfree_scale_thread()`, `rcu_scale_init()`, `rcu_scale_cleanup()`, `kfree_scale_init()`, and `kfree_scale_cleanup()`.

## Control Flow

Initialization selects a `struct rcu_scale_ops` by `scale_type`, initializes the flavor, optionally records GP kthread CPU time, and either starts the kfree test or creates reader/writer kthreads. Reader threads repeatedly enter and exit read-side critical sections with interrupts disabled to provide load. Writer threads wait for holdoff and system-running state, then repeatedly measure synchronous, expedited, or asynchronous grace-period waits, collecting duration samples until `MIN_MEAS` and `minruntime` are satisfied.

Async mode allocates per-writer callback blocks, limits in-flight waits with `gp_async_max`, and uses the selected flavor's barrier when saturated. Cleanup stops kthreads, prints per-writer duration samples and aggregate GP/batch counts, validates async freelist recovery, reports GP kthread CPU time, and invokes flavor cleanup.

The kfree mode starts kthreads that allocate many `struct kfree_obj` instances and free them through `kfree_rcu()`, `kfree_rcu_mightsleep()`, or `call_rcu()` emulation. It can self-test RCU lazy callback timing before the main loop and prints total time, batches, and memory footprint.

## Dependencies

This module depends on torture infrastructure, kthreads, completions/atomics, scheduler priority helpers, CPU affinity, SRCU, Tasks RCU conditionals, RCU tracing/update APIs, memory allocation, vmalloc/slab helpers, reboot/poweroff support, freezer/cpu helpers, jiffies/delay timing, and internal `rcu.h`.

## Integration Points

Kconfig `RCU_SCALE_TEST` and the RCU Makefile build this file as built-in or module. It uses public RCU/SRCU/Tasks APIs to generate load and internal `rcu.h` helpers for GP sequence and diagnostics. It can trigger `kernel_power_off()` after completion when configured for automated torture runs.

## Risks

This is a stress module and can consume significant CPU, memory, log bandwidth, and poweroff the system when `shutdown_secs` is set. Invalid `scale_type` or async settings fail initialization. Built-in tests run during boot constraints and normal GPs may be expedited until the system is fully running. Async freelist accounting must match `gp_async_max` at cleanup or callbacks were leaked/lost.

## Test and Build Signals

Build requires `CONFIG_RCU_SCALE_TEST` and selected flavor dependencies for Tasks variants. Runtime signals include `*-scale:` log lines with parameters, per-writer measurement counts, aggregate start/end/duration/gps/batches, writer-duration samples, optional RCU stats dumps for stuck writers, successful kfree totals, and clean module unload without torture cleanup warnings.
