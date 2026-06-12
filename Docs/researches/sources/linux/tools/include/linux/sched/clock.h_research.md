# Research: sources/linux/tools/include/linux/sched/clock.h

## Purpose

`sched/clock.h` is an empty compatibility header for tools code that includes the kernel scheduler clock interface. It exists so copied includes resolve without importing scheduler internals.

## Important APIs/Data Structures

This file defines no functions, macros, or data structures beyond its include guard `_TOOLS_PERF_LINUX_SCHED_CLOCK_H`.

## Control Flow

There is no control flow. Including the header is a no-op after preprocessing.

## Dependencies

The header has no include dependencies.

## Integration Points

It integrates with tools sources that retain kernel include lists but do not actually use scheduler clock APIs. Its presence keeps include compatibility for perf and related tools code.

## Risks

Any consumer that expects real scheduler clock functions will fail later with missing declarations or symbols. The emptiness is intentional, but it can hide that code was copied with unnecessary includes.

## Test/Build Signals

The main signal is compile success for sources that include this header without needing scheduler clock definitions. A missing-symbol error in a consumer indicates that the shim is insufficient for that use.
