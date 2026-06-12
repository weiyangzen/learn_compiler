# Research: sources/linux/tools/perf/util/affinity.h

## Purpose

Declares perf CPU affinity helper state and APIs.

## Important APIs/Data Structures

Defines `struct affinity` with `orig_cpus`, `sched_cpus`, and `changed`; declares setup, set, cleanup, and CPU-map affinity functions.

## Control Flow

Typical usage is setup once, call set for each target CPU during event setup, then cleanup to restore original process affinity.

## Dependencies

Includes bool and forward-declares `struct perf_cpu_map`.

## Integration Points

Used by perf event setup code and CPU map utilities that need temporary scheduler affinity control.

## Risks

Callers must not call `affinity__set` before successful setup and must cleanup exactly once for allocated masks.

## Test/Build Signals

Compile users and test affinity save/set/restore behavior across normal and constrained CPU masks.
