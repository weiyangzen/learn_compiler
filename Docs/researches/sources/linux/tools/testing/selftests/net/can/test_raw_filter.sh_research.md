# Research: sources/linux/tools/testing/selftests/net/can/test_raw_filter.sh

## Purpose
This shell wrapper prepares a CAN interface for the compiled raw filter test and reports its result through the kselftest shell helpers.

## Important APIs and Data Structures
The script defines `ALL_TESTS` with one entry, `test_raw_filter`. It uses `CANIF` with default `vcan0` and `BITRATE` with default `500000`. It sources the network selftest `lib.sh`, then uses `setup()`, `cleanup()`, and `test_raw_filter()` as the test lifecycle.

## Control Flow
On start, it installs an EXIT trap for cleanup, runs `setup()`, calls `tests_run`, and exits with `EXIT_STATUS`. `setup()` creates a vcan interface when `CANIF` starts with `vcan`; otherwise it configures the named interface as CAN with the requested bitrate. It then brings the interface up. `test_raw_filter()` runs `./test_raw_filter`, feeds its return code to `check_err`, and logs the test.

## Dependencies
The wrapper depends on `ip`, kernel CAN/vcan support, and the compiled `test_raw_filter` binary in the working directory. It also depends on `lib.sh` for `tests_run`, `check_err`, `log_test`, `ksft_skip`, and status tracking.

## Integration Points
This script is registered by the CAN Makefile as `TEST_PROGS`. It provides the environment contract for the C helper through `export CANIF`.

## Risks
Physical CAN setup is minimal and assumes the caller selected the right interface and bitrate. `pwd` is printed during setup, which may add noise to logs. Interface creation or type changes skip the test rather than attempting fallback.

## Test and Build Signals
A pass requires the interface to be up, the binary to run successfully, and `EXIT_STATUS` to remain successful after `tests_run`. Setup failures exit with `ksft_skip`.
