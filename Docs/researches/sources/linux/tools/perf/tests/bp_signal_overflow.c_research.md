# Research: sources/linux/tools/perf/tests/bp_signal_overflow.c

## Purpose
This test verifies that breakpoint events configured with a sample period deliver the expected number of overflow signals.

## Important APIs and Data Structures
`test_function` is the execute breakpoint target. `sig_handler` increments `overflows`. `bp_count` reads the total event count from the perf fd. Constants `EXECUTIONS` and `THRESHOLD` define expected totals.

## Control flow
The test installs SIGIO handling, opens a disabled execute breakpoint on `test_function` with `sample_period = THRESHOLD`, configures async signal delivery, enables it, calls the function `EXECUTIONS` times, disables it, reads the count, and compares count and overflow total.

## Dependencies
It depends on hardware breakpoint perf events, async SIGIO delivery, and `BP_SIGNAL_IS_SUPPORTED`.

## Integration points
Registered as `DEFINE_SUITE("Breakpoint overflow sampling", bp_signal_overflow)`.

## Risks
Signal coalescing, permissions, or unsupported hardware breakpoints can affect results. The test expects no missed executions and exact overflow delivery.

## Test and Build Signals
Runtime signal is count `10000` and overflow count `100`, producing `Ok`.
