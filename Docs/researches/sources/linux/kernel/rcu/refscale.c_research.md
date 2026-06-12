# Research: sources/linux/kernel/rcu/refscale.c

## Purpose
`refscale.c` is an RCU torture-framework benchmark module for measuring the scalability and per-loop cost of reference-acquisition mechanisms. It compares RCU/SRCU read-side primitives, refcounts, per-CPU counters, locks, interrupt/preemption masking, time reads, and SLAB_TYPESAFE_BY_RCU lookup patterns.

## Important APIs/Data Structures
- `struct ref_scale_ops` is the benchmark operation vector. Each scale type supplies optional `init()` and `cleanup()` hooks plus `readsection()` and `delaysection()` implementations.
- `struct reader_task` tracks each reader kthread, its start flag, wait queue, and most recent experiment duration.
- Global atomic counters `n_init`, `n_started`, `n_warmedup`, `n_cooleddown`, and `nreaders_exp` coordinate experiments across all reader kthreads.
- Operation tables include RCU, SRCU, SRCU-fast, SRCU-fast-up/down, optional Tasks RCU and Tasks Trace RCU, refcount, per-CPU increment variants, rwlock, rwsem, raw spinlock, irq/preempt/BH masking, clocks, jiffies, and typesafe lookup variants.
- `struct refscale_typesafe` models SLAB_TYPESAFE_BY_RCU objects with an atomic refcount, spinlock, seqlock, and invariant fields `a` and `b`.

## Control Flow
Module load enters `ref_scale_init()`. It selects `cur_ops` from the `scale_type` parameter, runs the selected init hook, prints parameters, normalizes `loops`, `nreaders`, and `nruns`, allocates per-reader state, starts reader kthreads, and starts `main_func()`.

Each reader kthread waits on its own wait queue until `main_func()` marks `start_reader`. It synchronizes with all other readers, performs a warm-up read section, optionally disables interrupts for the timed region when the tested operation allows it, measures one `rcu_scale_one_reader()` call with `ktime_get_mono_fast_ns()`, stores `last_duration_ns`, continues cool-down load until all readers finish, and wakes the main task when it is the final reader.

`main_func()` waits for all kthreads, performs global warm/cool loops, runs `nruns` experiments, releases all readers for each run, waits for completion on `main_wq`, prints per-reader durations via `process_durations()`, and finally prints average nanoseconds per loop for each run. If `shutdown_secs` is set, cleanup and `kernel_power_off()` are triggered after the run.

Typesafe tests build a `SLAB_TYPESAFE_BY_RCU` cache and an RCU-protected object array. `typesafe_delay_section()` randomly chooses an object, dereferences it under `rcu_read_lock()`, uses the selected acquire/release discipline, retries on failed acquisition or seqlock retry, delays if requested, and checks that object invariants remain stable.

## Dependencies
- RCU and SRCU APIs from `linux/rcupdate.h`, `linux/rcupdate_trace.h`, and `linux/srcu.h`.
- Torture framework helpers from `linux/torture.h` for parameters, random numbers, kthread creation, shutdown, and lifecycle cleanup.
- Kernel timing and delay APIs: `ktime_get_mono_fast_ns()`, `sched_clock()`, `local_clock()`, `jiffies`, `udelay()`, and `ndelay()`.
- Synchronization primitives used as benchmark subjects: `atomic_t`, per-CPU variables, `rwlock_t`, `rw_semaphore`, raw spinlocks, preemption/BH/IRQ control, seqlocks, and refcounts.
- SLAB allocator support for `kmem_cache_create()`, `SLAB_TYPESAFE_BY_RCU`, `kmem_cache_alloc()`, and `kmem_cache_free()`.

## Integration Points
- Exposed as a module through `module_init(ref_scale_init)` and `module_exit(ref_scale_cleanup)`.
- Configured primarily by `scale_type`, `loops`, `nruns`, `nreaders`, `readdelay`, `lookup_instances`, `holdoff`, `guest_os_delay`, `verbose`, and `shutdown_secs`.
- Uses kernel log output as the benchmark result interface. It emits one line per reader duration during each experiment and a final table of average per-loop times.
- Reuses SRCU static domains declared in the file and may switch `srcu_ctlp` to normal, fast, or fast-up/down SRCU based on the selected scale type.

## Risks
- This is a benchmarking harness, so results are sensitive to CPU affinity, interrupts, scheduler noise, holdoff timing, guest OS delay, and whether the selected operation requires interrupts enabled.
- `loops * nreaders` overflow is guarded and adjusted, but very high counts can still create long-running tests or noisy output.
- Typesafe lookup tests depend on correct acquire/release pairing. Failed allocation during `typesafe_init()` can return false after partially allocated state, requiring cleanup via the normal unwind path.
- Some operation types are compiled only under optional configs, so an unavailable `scale_type` is rejected during init.
- `shutdown_secs` can power off the kernel after completion or timeout, which is appropriate for automated torture runs but risky for interactive sessions.

## Test/Build Signals
- Successful load prints the selected `scale_type` and parameter summary with the `-ref-scale` log prefix.
- Reader startup is visible in verbose logs; normal progress shows `Experiment #N` duration blocks and a final `Runs Time(ns)` table.
- Invalid `scale_type` prints the list of supported scale types and returns `-EINVAL`.
- Init failures from operation setup, allocation failure, or kthread creation unwind through `ref_scale_cleanup()`.
- A successful run has no WARN output from duration underflow, invalid loop/reader adjustments beyond expected normalization, typesafe invariant checks, or torture init/cleanup errors.
