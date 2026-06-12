# Research: sources/linux/tools/perf/tests/workloads/inlineloop.c

## Purpose
This workload creates an inline call chain for perf tests that inspect inline frame reporting. It keeps the CPU in an always-inlined leaf loop until a signal ends the run.

## Important APIs/data structures
The file uses volatile global `a`, volatile `sig_atomic_t done`, an always-inline `leaf()`, an always-inline `middle()`, and a `noinline` `parent()`. The entry point is `inlineloop()`.

## Control flow
`inlineloop()` names the thread `perf-inlineloop`, parses an optional duration, installs signal handlers, arms an alarm, and calls `parent(sec)`. `parent()` calls `middle()`, which inlines `leaf()`. `leaf()` repeatedly adds its argument to `a` using a local label and `goto` until `done` changes.

## Dependencies
It depends on pthread thread naming, POSIX signal/alarm APIs, Linux compiler attributes for `always_inline` and `noinline`, and perf workload registration.

## Integration points
The workload is a profiling target for tests that expect a non-inlined parent with inlined middle/leaf frames in DWARF or other debug information.

## Risks
Compiler flags must honor the inline/noinline attributes and emit sufficient debug information for inline attribution. The tight loop consumes CPU until the alarm fires. Signal handling is the only normal exit.

## Test/build signals
Build success confirms compiler attribute compatibility. Runtime success is exit after the requested duration, with samples expected in the inlined leaf/middle path under `parent()`.
