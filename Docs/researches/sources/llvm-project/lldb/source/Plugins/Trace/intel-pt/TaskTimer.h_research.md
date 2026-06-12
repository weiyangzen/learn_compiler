# Research: sources/llvm-project/lldb/source/Plugins/Trace/intel-pt/TaskTimer.h

## Purpose
Declares simple timing utilities for measuring Intel PT plugin tasks. It supports named scoped timings, per-thread timing buckets, and a global timing bucket for reporting.

## Important APIs/data structures
- `ScopedTaskTimer::TimeTask`: template wrapper that measures a callable and returns its result.
- `ScopedTaskTimer::ForEachTimedTask`: callback iteration over recorded durations.
- `TaskTimer::ForThread`: per-tid timer lookup/creation.
- `TaskTimer::ForGlobal`: global timer access.
- Storage: `unordered_map<string, milliseconds>` for tasks and `DenseMap<tid_t, ScopedTaskTimer>` for thread scopes.

## Control flow
Callers wrap work in `TimeTask`, which samples steady-clock timestamps before and after invoking the callable and records the elapsed milliseconds under the given name. Reporting code later iterates the stored task durations.

## Dependencies
Uses LLDB tid types, LLVM `DenseMap`/`StringRef`, and standard chrono/function/unordered_map support.

## Integration points
Used by Intel PT decoding and likely trace info/reporting code to expose expensive operation durations such as instruction decoding.

## Risks
The template assumes the callable returns a value assignable to `auto result`; it does not support `void` callables. Timings are stored once per unique name due to `insert`, so duplicate names are not accumulated.

## Test/build signals
Build validates template use at call sites. Tests should include non-void timed callables, duplicate task names, and separate per-thread timer scopes.
