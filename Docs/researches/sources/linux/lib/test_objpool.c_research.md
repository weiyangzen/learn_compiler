# Research: sources/linux/lib/test_objpool.c

## Purpose

`test_objpool.c` stress-tests the lockless object pool API in synchronous and asynchronous modes. It measures object pop/push hit rates across per-CPU worker threads, optional hrtimer context, overrun conditions, and asynchronous pool teardown through RCU.

## Important APIs and Data Structures

- `struct ot_test` describes each scenario: async mode, object size, duration, delay, normal/IRQ bulk counts, hrtimer period, name, and result data.
- `struct ot_data` holds synchronization, stop state, allocation accounting, object hit/miss totals, and duration.
- `struct ot_item` is per-CPU worker state with pool pointer, hrtimer, bulk counts, stats, and timing.
- `struct ot_context` wraps `struct objpool_head`, owner test, and RCU callback state.
- APIs under test include `objpool_init()`, `objpool_pop()`, `objpool_push()`, `objpool_drop()`, and `objpool_fini()`.

## Control Flow

`ot_mod_init()` iterates over predefined sync, hrtimer, overrun, async, and async-plus-hrtimer cases. Each test initializes shared data, creates a pool sized to `num_possible_cpus() << 3`, starts one worker per online CPU, releases them after a short staging delay, runs for the configured duration, sets a stop flag, waits for workers, finalizes the pool, and prints performance plus memory accounting. Synchronous mode returns objects with `objpool_push()` and finalizes directly. Asynchronous mode recycles objects until stop, then drops objects with `objpool_drop()` and waits for an RCU finalization callback before reporting.

## Dependencies

The module depends on completions, kthreads, slab allocation, vmalloc accounting fields, delays, hrtimers, RCU, per-CPU storage, atomics, and `<linux/objpool.h>`.

## Integration Points

The test integrates with normal thread context and hrtimer callback context to exercise object-pool operations under concurrent access. Asynchronous tests integrate with the objpool release callback and RCU teardown path.

## Risks

The module is performance-oriented and logs summaries rather than returning detailed pass/fail counts. It returns `-EAGAIN` intentionally after all scenarios, so callers must inspect logs. Timing, CPU online state, and allocation pressure can materially affect hit/miss rates. The hrtimer path exercises pool operations from interrupt-like context, making GFP choice and synchronization important.

## Test and Build Signals

Each scenario logs per-CPU and aggregate hit/miss counts plus allocation accounting. The final summary lists duration and hits/misses for every case. The init function deliberately returns `-EAGAIN` to avoid staying loaded after the benchmark.
