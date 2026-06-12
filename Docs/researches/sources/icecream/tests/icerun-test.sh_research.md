# Research: sources/icecream/tests/icerun-test.sh

## Purpose
This shell script is a timing-sensitive worker used by `icerun` tests. It marks a run as active, sleeps for a short period, then marks it complete.

## Important APIs/Data Structures
- Positional arguments: target directory and numeric suffix.
- Marker files: `running<num>` and `done<num>`.
- Optional environment variable `ICERUN_TEST_VALGRIND`.

## Control Flow
- The script validates that both arguments are present.
- It touches the running marker, sleeps `0.2` seconds normally or `1` second under valgrind, removes the running marker, creates the done marker, and exits `0`.

## Dependencies
- `/bin/bash`, `touch`, `sleep`, and `rm`.

## Integration Points
- The harness can count concurrent `running*` files or completed `done*` files to verify `icerun` scheduling behavior.

## Risks
- Like other timing-based tests, this is sensitive to host load and filesystem latency.

## Test/Build Signals
- The presence or absence of marker files is the observable runtime signal for scheduling correctness.
