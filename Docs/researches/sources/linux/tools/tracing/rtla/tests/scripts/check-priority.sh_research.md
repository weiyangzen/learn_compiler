# Research: sources/linux/tools/tracing/rtla/tests/scripts/check-priority.sh

## Purpose
`check-priority.sh` verifies that processes matching a command name have expected scheduling policy and priority values.

## Important APIs/Data Structures
It uses positional arguments: process name pattern, expected scheduling policy text, and expected priority text. It shells out to `pgrep` and `chrt -p`.

## Control Flow
The script finds PIDs with `pgrep ^$1`. For each PID, it runs `chrt -p`, extracts text after `:`, checks the first line against the expected policy, and checks the last line against the expected priority. If all checks pass, it prints `Priorities are set correctly`.

## Dependencies
It depends on bash, procps `pgrep`, util-linux `chrt`, `cut`, `head`, `tail`, and `grep`.

## Integration Points
RTLA shell tests can use this helper to validate that timerlat/osnoise threads received scheduling attributes configured by `-P` or related options.

## Risks
The process selector is a raw regex anchored only at the start, so overlapping command names can match. `chrt` output text is locale-sensitive; the test harness sets `LC_ALL=C` in `engine.sh`, which should stabilize it when sourced.

## Test/Build Signals
There is no build step. Runtime success requires visible matching PIDs and permission to inspect their scheduling attributes.
