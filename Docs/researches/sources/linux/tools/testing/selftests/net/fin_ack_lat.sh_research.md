# Research: sources/linux/tools/testing/selftests/net/fin_ack_lat.sh

## Purpose

`fin_ack_lat.sh` wraps the `fin_ack_lat` binary and turns its latency-spike output into a kselftest-style pass/fail result. It is specifically scoped to detecting FIN/ACK race latency spikes over a fixed runtime.

## Important APIs and Data Structures

- `tmpfile` stores captured stdout from the helper.
- `cleanup()` kills running `fin_ack_lat` processes and removes the temporary log.
- `do_test()` starts `./fin_ack_lat`, sleeps for the requested runtime, counts lines in the temporary log, and fails if any spike lines were emitted.
- The current invocation runs `do_test "30"`.

## Control Flow

The script enables `set -e`, creates a temporary file, and registers `cleanup()` on `EXIT`. `do_test()` starts the helper in the background while piping stdout through `tee` into the temporary file. After sleeping for 30 seconds, it counts the number of captured lines. A nonzero line count prints `FAIL: <n> spikes detected` and returns failure; otherwise the script prints `test done`.

## Dependencies

The script depends on a compiled `./fin_ack_lat` binary in the current directory, `mktemp`, `pidof`, `kill`, `tee`, `wc`, `awk`, `sleep`, and normal shell behavior. It assumes the helper prints only when it detects a latency spike.

## Integration Points

This is the executable test entry point for the C helper. It integrates with kselftest by exiting nonzero when the helper reports spikes and zero when no spikes are observed for the runtime.

## Risks

`cleanup()` kills every process named `fin_ack_lat`, not just the background PID started by this script, which can affect concurrent runs. Because `set -e` is enabled, `kill $(pidof fin_ack_lat)` can make cleanup brittle if no process is found. The fixed 30-second runtime can miss rare races or be too long for constrained test environments. Any unexpected helper stdout is treated as failure.

## Test and Build Signals

Expected success is no output from `fin_ack_lat` during the 30-second window followed by `test done` and exit status `0`. Failure is a nonzero line count in the temporary log and a `FAIL: ... spikes detected` message. The test requires the C helper to have been built before execution.
