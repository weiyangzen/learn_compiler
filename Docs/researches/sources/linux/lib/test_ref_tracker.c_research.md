# Research: sources/linux/lib/test_ref_tracker.c

## Purpose

`test_ref_tracker.c` is a self-test for the reference tracker diagnostic facility. It deliberately allocates references from distinct call sites, frees most of them, double-frees one tracker, and exits the tracker directory with leaks still present to exercise warning/reporting paths.

## Important APIs and Data Structures

- `static struct ref_tracker_dir ref_dir` owns the tracking directory.
- `static struct ref_tracker *tracker[20]` stores individual allocations.
- `TRT_ALLOC()` generates noinline allocation wrappers so reports contain distinct stack traces.
- `ref_tracker_dir_init()`, `ref_tracker_alloc()`, `ref_tracker_free()`, and `ref_tracker_dir_exit()` are the APIs under test.
- `test_ref_tracker_timer` allocates one tracker from timer context with `GFP_ATOMIC`.

## Control Flow

`test_ref_tracker_init()` initializes a tracker directory with a limit/name, arms a timer, and allocates tracker slots 1 through 19 through distinct wrappers. It frees slots 2 through 19, then intentionally attempts to free tracker 2 a second time. It waits until the timer callback allocates tracker 0, then calls `ref_tracker_dir_exit()`, which should report the still-live tracker 0 and tracker 1 allocations. The exit function is empty.

## Dependencies

The module depends on init/module support, delays, slab allocation, timers, and `<linux/ref_tracker.h>`. It uses atomic state to synchronize with the timer callback.

## Integration Points

The test integrates with the kernel's debug reference tracking infrastructure and timer subsystem. Distinct noinline wrappers are part of the integration because stack traces are a key diagnostic output of `ref_tracker`.

## Risks

This test intentionally triggers warnings, leaks from the tracker perspective, and a double-free diagnostic. That makes it unsuitable for environments that treat any kernel warning as a hard failure unless the expected warnings are filtered. Timer timing is simple but still asynchronous; the init path waits on an atomic flag before final directory exit.

## Test and Build Signals

Module load returning `0` does not mean “no warnings”; expected output includes diagnostics for a double free and two unfreed trackers. Build success confirms the ref-tracker APIs are available, while runtime validation is primarily by inspecting kernel logs.
