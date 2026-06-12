# Research: sources/linux/lib/fault-inject.c

## Purpose

`fault-inject.c` implements the generic kernel fault injection policy engine and optional debugfs/configfs control surfaces.

## Important APIs and Data Structures

- `struct fault_attr` carries probability, interval, remaining times, byte space, task filter, verbosity, ratelimit, and optional stacktrace filters.
- `setup_fault_attr()` parses boot-style `<interval>,<probability>,<space>,<times>` settings.
- `should_fail_ex()` evaluates whether a fault should be injected.
- `should_fail()` is the exported default wrapper.
- `fault_create_debugfs_attr()` creates debugfs controls.
- `fault_config_init()` initializes configfs-backed fault configuration when enabled.

## Control Flow

The evaluator first honors per-task `fail_nth` if present, including stacktrace filtering. Otherwise it exits early for zero probability, task-filter mismatch, exhausted `times`, failed stacktrace requirements, or remaining `space` larger than the requested size. Interval filtering counts calls and only continues on matching intervals. Probability is checked with a per-CPU pseudo-random state. On failure it optionally logs and decrements `times` unless unlimited.

Debugfs creation initializes random state, creates files for basic attributes, and adds stacktrace filter controls when configured. The configfs path defines typed show/store helpers and an attribute array for the same policy fields.

## Dependencies

The file uses per-CPU pseudo-random state, task state, atomics, stacktrace capture, debugfs, configfs, ratelimit logging, kernel parsing helpers, and `linux/fault-inject.h`.

## Integration Points

Specific injectors embed a `struct fault_attr`, expose it through boot params/debugfs/configfs, and call `should_fail()` from the failure point. Task-level failure controls and stacktrace filters let tests target particular callers.

## Risks

Probability uses non-cryptographic randomness by design. Shared mutable fields such as `count` are not fully serialized, so callers should expect test-oriented behavior rather than exact accounting under heavy concurrency. Stacktrace filter depth is capped. Incorrect `space` or `times` settings can suppress injection unexpectedly.

## Test and Build Signals

Signals include boot parsing success/failure, zero probability always passing, interval and probability gates, `times` decrementing, `space` subtraction, `FAULT_NOWARN` suppressing logs, stacktrace require/reject ranges, debugfs file creation, and configfs show/store parsing for every exposed field.
