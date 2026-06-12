# Research: sources/linux/tools/perf/tests/shell/daemon.sh

## Purpose
Tests `perf daemon` list, reconfig, stop, signal, ping, and lock behavior with temporary daemon configs.

## Important APIs/Data Structures
Shell helpers `check_line_first`, `check_line_other`, `daemon_start`, `daemon_exit`, and test functions. Uses config sections `[daemon]` and `[session-*]`, colon-delimited `perf daemon -x:` output, control/ack paths, and session base/output dirs.

## Control Flow
Each subtest creates a temporary config/base, starts the daemon, waits for `ping`, validates list fields, changes config files to test reconfiguration, stops sessions, signals output rotation, verifies pings, and confirms lock rejection for a second daemon.

## Dependencies
Requires `perf daemon`, `tail --pid`, awk, mktemp, and permission to record `cpu-clock`/`task-clock`.

## Integration Points
End-to-end coverage of perf daemon config parsing, process supervision, IPC files, output switching, and locking.

## Risks
Timing loops can fail on slow systems. The script uses live background processes and must clean them reliably.

## Test/Build Signals
Global `error` accumulates failures. Exit 0 means all daemon subtests passed.
