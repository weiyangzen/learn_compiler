# Research: sources/linux/tools/testing/selftests/futex/run.sh

## Purpose
Top-level shell runner for futex selftests.

## Important APIs/Data Structures
Uses terminal color probing via `tput`, exports `USE_COLOR`, and runs the `functional` runner.

## Control Flow
Attempts to set a terminal color, records whether color is available, exports the flag, then changes into `functional` and executes `./run.sh`.

## Dependencies
Requires shell, `tput`, and built/installed functional tests.

## Integration Points
Registered by the futex Makefile as `TEST_PROGS`.

## Risks
Only functional tests are currently run despite the historical comment mentioning performance and stress directories.

## Test/Build Signals
Exit status is the functional runner's exit status.
