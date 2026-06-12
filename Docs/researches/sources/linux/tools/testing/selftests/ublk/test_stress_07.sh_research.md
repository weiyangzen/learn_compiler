# Research: sources/linux/tools/testing/selftests/ublk/test_stress_07.sh

## Purpose
Stress-tests ublk behavior during disruptive lifecycle operations: user-copy I/O while killing the ublk server.

## Important APIs/Data Structures
Defines a wrapper around shared helper `run_io_and_kill_daemon` that captures `ERR_CODE` and prints failing arguments. Uses `_create_backfile`, `_have_program fio`, `_have_feature` gates, background jobs, and `wait` to run target combinations concurrently.

## Control Flow
After prerequisites and test preparation, creates backing files for loop/stripe targets, launches the matrix `user-copy null, loop, and stripe with fixed-fd disabled and per-I/O task variants`, waits for each wave, then cleans up and reports. Null tests use larger logical I/O sizes while loop/stripe use fixed backing files.

## Dependencies
Sources `test_common.sh` from the same directory for `_prep_test`, `_cleanup_test`, `_add_ublk_dev`, `_check_add_dev`, backing-file setup, fio wrappers, feature probes, and result reporting. It interacts with `/dev/ublkb*`, sysfs ublk state, and external tools when noted. Requires `fio`; some paths require `ZERO_COPY`, `AUTO_BUF_REG`, `PER_IO_DAEMON`, or `BATCH_IO` features.

## Integration Points
Provides broad disruptive coverage of ublk target implementations, queue counts, copy modes, auto zero-copy registration, per-I/O tasks, batch mode, and daemon/device teardown behavior.

## Risks
The shared `ERR_CODE` variable is updated by concurrent background functions, so failure aggregation is imperfect. Stress workloads can leave state if killed mid-run. Feature-gated branches make coverage differ significantly between kernels.

## Test/Build Signals
Executed through the ublk selftest harness. Success is the final `_show_result` status; missing tools or unsupported kernel features use `UBLK_SKIP_CODE`. These scripts generally require root privileges, the ublk control program, and a kernel with the target ublk feature enabled. Passing requires every launched helper in each wave to complete with zero and no cleanup failure.
