# Research: sources/linux/tools/testing/selftests/rseq/run_timeslice_test.sh

## Purpose
Runs the rseq time-slice extension test only when the optimized rseq mode is supported.

## Important APIs/Data Structures
Uses `GLIBC_TUNABLES` to disable libc rseq registration, calls `./check_optimized`, and then runs `./slice_test`.

## Control Flow
The script exports the tunable, probes optimized support, exits zero with a skip message if unsupported, and otherwise executes the slice test.

## Dependencies
Depends on bash, `check_optimized`, `slice_test`, and kernel/libc support for rseq optimized registration and slice extension probing.

## Integration Points
Acts as the kselftest wrapper for the rseq slice-extension fixture.

## Risks
Unsupported optimized mode is converted to a successful skip, so callers need log parsing to distinguish skipped coverage from executed coverage. Missing binaries produce shell failures.

## Test/Build Signals
Build/install must place both helper binaries beside the script. Runtime pass is the `slice_test` exit code.
