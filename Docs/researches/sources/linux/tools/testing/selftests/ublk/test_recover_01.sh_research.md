# Research: sources/linux/tools/testing/selftests/ublk/test_recover_01.sh

## Purpose
Runs ublk basic recovery after daemon kill while I/O is active. It validates that recovery-oriented options preserve test completion across target types.

## Important APIs/Data Structures
Defines a small wrapper around `run_io_and_recover 256M "kill_daemon"` that records `ERR_CODE` and reports immediate failure context. Uses `_create_backfile` for loop and stripe backings and launches multiple target combinations in the background with `wait` barriers.

## Control Flow
Checks feature/tool prerequisites, prepares the recovery test, creates one 256M loop backing and two 128M stripe backing files, then runs the matrix: null, loop, and stripe targets; buffered, unbuffered, and reissue `-i 1` variants. Each group is started in parallel and synchronized before cleanup.

## Dependencies
Sources `test_common.sh` from the same directory for `_prep_test`, `_cleanup_test`, `_add_ublk_dev`, `_check_add_dev`, backing-file setup, fio wrappers, feature probes, and result reporting. It interacts with `/dev/ublkb*`, sysfs ublk state, and external tools when noted. Requires `fio`; feature-gated variants also require the named ublk feature.

## Integration Points
Exercises shared ublk recovery helper behavior across target types and I/O modes, including daemon kill or quiesce paths, recovery flag `-r 1`, optional batching, and optional reissue semantics.

## Risks
Parallel background jobs all write `ERR_CODE`, so a late success could mask an earlier failure depending on shell timing. Recovery failures may also leave device state that cleanup must repair. Feature availability determines coverage breadth.

## Test/Build Signals
Executed through the ublk selftest harness. Success is the final `_show_result` status; missing tools or unsupported kernel features use `UBLK_SKIP_CODE`. These scripts generally require root privileges, the ublk control program, and a kernel with the target ublk feature enabled. Passing means all parallel recovery helper invocations return zero and the final result code remains zero.
