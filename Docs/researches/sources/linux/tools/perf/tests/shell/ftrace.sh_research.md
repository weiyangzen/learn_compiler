# Research: sources/linux/tools/perf/tests/shell/ftrace.sh

## Purpose
Tests perf ftrace list, trace, latency, and profile modes.

## Important APIs/Data Structures
Uses root check, temporary output, `perf ftrace -F`, `perf ftrace trace --graph-opts`, `perf ftrace latency -T`, and `perf ftrace profile`.

## Control Flow
The list test captures sleep-related syscall functions. The trace test runs `sleep 0.1`, verifies headers and `sleep()`, and picks a target syscall. Latency and profile tests then verify header/profile output and a clock_nanosleep timing line.

## Dependencies
Requires root, ftrace support, tracefs/debugfs access, and sleep syscall symbol visibility.

## Integration Points
End-to-end coverage of perf ftrace command modes and graph options.

## Risks
Function names differ by architecture; the test searches variants but still depends on clock_nanosleep-like output.

## Test/Build Signals
Non-root exits 2. Any grep failure under `set -e` exits nonzero.
