# Research: sources/linux/tools/perf/tests/shell/lib/probe.sh

## Purpose
Provides skip helpers for perf probe and perf trace command availability.

## Important APIs/Data Structures
Defines `skip_if_no_perf_probe` and `skip_if_no_perf_trace`; both run perf subcommands and grep for unavailable-command messages.

## Control Flow
Each helper returns 2 if the associated command is unavailable, otherwise 0.

## Dependencies
Requires perf executable in PATH and grep.

## Integration Points
Shared by shell tests that need optional probe or trace command support.

## Risks
Availability detection depends on specific error text such as `is not a perf-command`.

## Test/Build Signals
Return 2 means caller should skip; return 0 means proceed.
