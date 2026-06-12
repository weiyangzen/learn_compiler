# Research: sources/linux/tools/tracing/rtla/tests/engine.sh

## Purpose
`engine.sh` is the shared shell harness for RTLA tests. It counts tests, runs commands, checks exit codes and output regexes, manages timeouts, and resets osnoise tracefs state between runs.

## Important APIs/Data Structures
The primary shell functions are `test_begin`, `reset_osnoise`, `check`, `check_with_osnoise_options`, `set_timeout`, `unset_timeout`, `set_no_reset_osnoise`, `unset_no_reset_osnoise`, and `test_end`. Global variables include `RTLA`, `TEST_COUNT`, `TIMEOUT`, `NO_RESET_OSNOISE`, and the test counter `ctr`.

## Control Flow
Tests first call `test_begin()`. In dry-count mode, `check()` only increments `ctr`. `test_end()` re-execs the script with `TEST_COUNT` set, causing the second pass to emit TAP `1..N` and run commands. Each real check optionally resets tracefs, runs RTLA under `stdbuf` and optional `timeout`, compares output, and prints `ok` or `not ok`.

## Dependencies
It depends on bash, tracefs mounted at `/sys/kernel/tracing`, `timeout`, `stdbuf`, `grep`, `col`, and root-like permissions for tracefs writes.

## Integration Points
RTLA `.t` test scripts source this harness and pass command fragments for `osnoise`, `timerlat`, and `hwnoise` cases.

## Risks
Commands are run through `eval`, so callers must quote carefully. `reset_osnoise()` assumes kernel defaults and known instance names. Output regex checks are optional, so tests without patterns validate only exit status.

## Test/Build Signals
The harness emits TAP-compatible output. Successful execution requires a kernel with osnoise/timerlat tracefs controls and the `rtla` binary selected by `RTLA` or `./rtla`.
