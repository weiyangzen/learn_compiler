# Research: sources/linux/tools/testing/selftests/ublk/test_stress_05.sh

## Purpose
Stress-tests removing recovery-enabled ublk devices after forcibly killing their daemon while fio I/O is still running.

## Important APIs/Data Structures
Overrides a local `run_io_and_remove` that adds a ublk device, launches a time-based fio readwrite workload, sleeps, kills the daemon PID with `kill -9`, then calls `__remove_ublk_dev_return`. The wrapper `ublk_io_and_remove` records failure status.

## Control Flow
Requires fio, prepares the recovery-enabled stress test, creates two loop backing files, runs null and loop devices for reissue values 0 and 1 with recovery enabled, repeats for zero-copy and auto-zero-copy features when available, and adds per-I/O task variants if supported.

## Dependencies
Sources `test_common.sh` from the same directory for `_prep_test`, `_cleanup_test`, `_add_ublk_dev`, `_check_add_dev`, backing-file setup, fio wrappers, feature probes, and result reporting. It interacts with `/dev/ublkb*`, sysfs ublk state, and external tools when noted. Requires `fio`, daemon PID discovery, signal permission, and optional `ZERO_COPY`, `AUTO_BUF_REG`, and `PER_IO_DAEMON` features.

## Integration Points
Targets the intersection of active I/O, daemon death, recovery mode `-r 1`, optional reissue `-i`, and device removal. It is a regression test for cleanup robustness when the userspace server disappears mid-flight.

## Risks
The local helper launches fio in the background but does not explicitly wait for or terminate fio after device removal, relying on failure propagation. It uses `kill -9`, so daemon cleanup hooks cannot run. A final per-I/O branch reuses the last `reissue` value from an earlier loop.

## Test/Build Signals
Executed through the ublk selftest harness. Success is the final `_show_result` status; missing tools or unsupported kernel features use `UBLK_SKIP_CODE`. These scripts generally require root privileges, the ublk control program, and a kernel with the target ublk feature enabled. Passing means device removal succeeds after daemon kill for every supported mode.
