# Research: sources/linux/tools/testing/selftests/livepatch/test-ftrace.sh

## Purpose
Tests livepatch interaction with ftrace enablement and function tracing.

## Important APIs/Data Structures
Uses `set_ftrace_enabled`, `load_failing_mod`, `load_lp`, `trace_function`, `check_traced_functions`, and module `test_klp_livepatch`.

## Control Flow
First scenario disables `kernel.ftrace_enabled`, expects livepatch load failure, re-enables ftrace, loads the patch, and verifies ftrace cannot be disabled while patched. Later scenarios trace the patched replacement function and the original target function while ensuring the livepatch remains effective.

## Dependencies
Depends on ftrace sysctl, tracing filesystem, `/proc/cmdline`, and livepatch module output.

## Integration Points
Exercises the ftrace backend used by livepatch and shares tracing helpers from `functions.sh`.

## Risks
The expected failure code/message for ftrace handler registration must match the running kernel. Trace buffers must be cleaned between scenarios.

## Test/Build Signals
Success includes expected load failure with ftrace off, patched `/proc/cmdline` output with ftrace on, and traced function names appearing in the trace log.
