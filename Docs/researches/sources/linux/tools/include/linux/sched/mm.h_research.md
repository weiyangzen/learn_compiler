# Research: sources/linux/tools/include/linux/sched/mm.h

## Purpose

`sched/mm.h` is a minimal scheduler/memory compatibility header for tools builds. It supplies `might_alloc()` so kernel-derived allocation paths can compile outside the kernel.

## Important APIs/Data Structures

The only API is `might_alloc(gfp)`, defined as an empty `do { } while (0)` macro. It accepts a GFP argument but performs no check.

## Control Flow

There is no runtime control flow. Calls are compiled away.

## Dependencies

The file has no include dependencies. It assumes callers already know any GFP type names they pass in surrounding code.

## Integration Points

It integrates with Linux allocation code that uses `might_alloc()` as a debug or scheduling annotation before allocations. Tools builds keep source compatibility without needing kernel scheduler state.

## Risks

The shim removes debug checking about allocation context. Tools code cannot rely on it to detect sleeping-while-atomic or reclaim-context bugs.

## Test/Build Signals

Build success is the primary signal. If tools need allocation-context diagnostics, tests must come from separate instrumentation because this header intentionally provides none.
