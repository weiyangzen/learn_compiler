# Research: sources/linux/include/linux/ref_tracker.h

## Purpose
This header declares optional reference tracking diagnostics. When `CONFIG_REF_TRACKER` is enabled, it records reference allocations/frees with stack depot support and can expose active or quarantined references for leak debugging.

## Important APIs/Data Structures
`struct ref_tracker_dir` stores a spinlock, quarantine capacity, refcounts for untracked/no-tracker cases, dead state, active and quarantine lists, and a static class name. Public APIs include `ref_tracker_dir_init()`, `ref_tracker_dir_exit()`, debugfs helpers, print/snprint helpers, `ref_tracker_alloc()`, and `ref_tracker_free()`.

## Control Flow
With tracking enabled, initialization sets up active/quarantine lists, lock, quarantine count, diagnostic refcounts, class name, debugfs state, and stack depot. Alloc/free calls update tracker records in the implementation. With tracking disabled, all helpers compile to no-ops or success returns.

## Dependencies
The header depends on refcounting, spinlocks, list heads, stack depot, gfp flags, and optionally debugfs. Behavior is controlled by `CONFIG_REF_TRACKER` and `CONFIG_DEBUG_FS`.

## Integration Points
Subsystems embed `struct ref_tracker_dir` to diagnose references to an object class. Debugfs integration can expose directories or symlinks, while print helpers allow logs when leaks are detected.

## Risks
The `class` string must be static. Callers must pair allocation and free operations and must not treat disabled tracking as proof that reference lifetimes are correct. Quarantine limits affect how much history remains available for debugging.

## Test/Build Signals
Build signals include enabled and disabled `CONFIG_REF_TRACKER` builds, plus debugfs and non-debugfs variants. Runtime signals include expected active-reference reports, stack traces in debug output, and no functional behavior change when tracking is compiled out.
