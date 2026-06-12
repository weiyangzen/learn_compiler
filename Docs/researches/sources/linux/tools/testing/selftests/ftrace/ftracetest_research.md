# Research: sources/linux/tools/testing/selftests/ftrace/ftracetest

## Purpose
Full shell harness for ftrace unit tests, including testcase discovery, tracefs/debugfs setup, logging, result aggregation, KTAP output, and optional RV test mode.

## Important APIs/Data Structures
Defines option parsing, result codes (`PASS`, `FAIL`, `UNRESOLVED`, `UNTESTED`, `UNSUPPORTED`, `XFAIL`), signal-based result propagation, log helpers, and per-test execution functions.

## Control Flow
Requires root, disables RT runtime throttling, discovers/mounts tracefs or debugfs, parses options, prepares logs, sources `test.d/functions`, runs each `.tc` file, repeats instance-capable tests in a tracing instance, summarizes results, restores system state, and exits aggregate status.

## Dependencies
Requires shell utilities, root access, tracefs/debugfs, writable scheduler sysctl, `test.d/functions`, and the testcase directory.

## Integration Points
Called directly by developers or indirectly via `ftracetest-ktap`; testcases use sourced helper functions and realtime signal helpers to report outcome.

## Risks
Touches global tracing and scheduler state. Interrupted runs must still cleanup to restore `sched_rt_runtime_us` and unmount temporary tracefs/debugfs mounts.

## Test/Build Signals
Text or KTAP output lists each case and final totals; nonzero exit indicates at least one failed/undefined or policy-promoted unsupported/unresolved case.
