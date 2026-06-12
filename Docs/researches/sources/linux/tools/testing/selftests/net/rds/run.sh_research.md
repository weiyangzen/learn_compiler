# Research: sources/linux/tools/testing/selftests/net/rds/run.sh

## Purpose

`run.sh` is the RDS selftest orchestrator. It validates the environment and kernel configuration, runs the Python RDS workload under `strace`, captures diagnostics, and optionally generates gcov HTML coverage for `net/rds`.

## Important APIs/Data Structures

- `current_dir`, `build_dir`, `ksrc_dir`, `kconfig`, and `obj_dir` locate source, config, and RDS object paths.
- `check_env()`, `check_conf()`, `check_gcov_conf()`, and `check_gcov_env()` implement skip and coverage gating.
- Runtime options are `LOG_DIR`, `PLOSS`, `PCORRUPT`, and `PDUP`.
- `GCOV_CMD` may be adjusted to match the installed GCC version.

## Control Flow

The script locates its build directory, sources `settings` for timeout, parses options, checks userspace tools and kernel config, and determines whether gcov can run. It recreates the log and coverage directories, runs `test.py` under `strace` with timeout and netem parameters, saves `dmesg`, then either copies gcov data out of debugfs and runs `gcovr` or skips coverage. It reports PASS or FAIL based on the Python test exit status.

## Dependencies

Dependencies include a configured kernel source tree, `strace`, `tcpdump`, Python 3.9 or newer, `gcov`/`gcovr` for coverage, debugfs gcov data for coverage, and the kernel config options prepared by `config.sh`.

## Integration Points

It integrates with the generated `include.sh` from the Makefile, the `settings` timeout used by kselftest, `test.py` for actual traffic, and the kernel gcov filesystem for coverage collection.

## Risks

Coverage requires matching GCC and gcov versions and specific kernel config. Copying gcov data writes paths relative to `/`, so this is intended for controlled VM/root test environments. The script unsets `KBUILD_OUTPUT`, which assumes source/object layout relative to the selftest build path.

## Test/Build Signals

Skip conditions exit with kselftest code 4 and clear messages. Runtime logs include `rds-strace.txt`, pcap files from `test.py`, and `dmesg.out`. Success prints `PASS: Test completed successfully`; failure prints `FAIL: Test failed` and exits with the Python test status.
