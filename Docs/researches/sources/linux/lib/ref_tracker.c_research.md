# Research: sources/linux/lib/ref_tracker.c

## Purpose
This file implements reference tracking diagnostics for kernel objects. It records allocation and free stack traces for references, reports leaks at directory teardown, detects double frees, and optionally exposes live reference summaries through debugfs.

## Important APIs/Data Structures
`struct ref_tracker` stores list linkage, a dead flag, and stack depot handles for allocation and free sites. `struct ref_tracker_dir` is supplied by the public header and owns active and quarantine lists, counters, class name, and lock. Exported APIs include `ref_tracker_alloc()`, `ref_tracker_free()`, `ref_tracker_dir_print_locked()`, `ref_tracker_dir_print()`, `ref_tracker_dir_snprint()`, `ref_tracker_dir_exit()`, and debugfs helpers `ref_tracker_dir_debugfs()` and `ref_tracker_dir_symlink()`.

## Control Flow
Allocation records a stack trace, saves it in stack depot, and links a tracker into `dir->list`; allocation failure increments an untracked counter. Free handles no-tracker and untracked cases, records the free stack, checks for already-dead trackers, moves the tracker to quarantine, and frees the oldest quarantined item when capacity is exhausted. Directory exit marks the directory dead for debugfs, drains quarantine, prints and frees live trackers, and warns on leaks or counter imbalance. Debugfs uses xarrays to register dentries and symlinks and defers removal to a work item when directories die.

## Dependencies
The file depends on lists, spinlocks, refcount helpers, stacktrace, stackdepot, seq_file, slab allocation, optional debugfs, xarray, and workqueues. Printing uses a small `ostream` abstraction to target printk, buffers, or seq files.

## Integration Points
Subsystems embed or own `struct ref_tracker_dir` instances to diagnose leaked references. Debugfs integration creates entries under `ref_tracker` during late init and can be called again for directories created before debugfs is ready.

## Risks
Tracking allocation can fail; the code records that with `untracked` but diagnostics become incomplete. `ref_tracker_free()` requires callers to pass the same tracker pointer returned by allocation; double frees are detected and warned. Debugfs lifetime is subtle because directory memory can disappear during reads, so the xarray mark-and-reap protocol must remain synchronized with `dir->lock`.

## Test/Build Signals
There is no standalone test in this work item. Runtime signals are leak reports from `ref_tracker_dir_exit()`, double-free diagnostics with allocation/free stacks, and debugfs output under `/sys/kernel/debug/ref_tracker` when enabled.

