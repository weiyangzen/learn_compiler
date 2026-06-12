# Research: sources/linux/tools/testing/selftests/ublk/utils.h

## Purpose
Collects small utility macros, a CPU-set backed allocator, and logging/assertion helpers for ublk userspace selftest support code.

## Important APIs/Data Structures
Defines `min`, `ARRAY_SIZE`, `offsetof`, `container_of`, `round_up`, `struct allocator`, `allocator_init`, `allocator_deinit`, `allocator_get`, `allocator_put`, `allocator_get_val`, `ilog2`, debug mask bits, `ublk_err`, `ublk_log`, `ublk_dbg`, and `ublk_assert`.

## Control Flow
Allocator initialization allocates a dynamic CPU set sized by the caller. `allocator_get` scans for the first clear bit, sets it, and returns the index; `allocator_put` clears a valid index. Logging helpers print to stdout/stderr based on global `ublk_dbg_mask`.

## Dependencies
Uses glibc CPU allocation macros (`CPU_ALLOC`, `CPU_SET_S`, `CPU_ISSET_S`, `CPU_FREE`), stdio varargs, `assert`, and an external `ublk_dbg_mask` definition provided by another ublk component.

## Integration Points
Supports ublk userspace server/test internals that need simple per-thread index allocation, debug tracing, and kernel-style convenience macros without depending on kernel headers for every helper.

## Risks
The allocator is not synchronized and is intended for simple/single-threaded or externally serialized use. Macro helpers can evaluate arguments more than once. `container_of` casts through integer types and assumes standard layout expectations.

## Test/Build Signals
Compilation validates header availability and inline helper type usage. Runtime signals are indirect through users of the allocator and logging helpers.
