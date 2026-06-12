# Research: sources/linux/tools/testing/selftests/ublk/test_generic_06.sh

## Purpose
This shell test verifies fast cleanup/error propagation when a fault-inject ublk server dies with outstanding I/O.

## Important APIs and Data Structures
The script uses shared helpers from `test_common.sh`, especially `_prep_test`, `_have_feature`, `_have_program`, `_create_backfile`, `_add_ublk_dev`, `_check_add_dev`, `_mkfs_mount_test`, `_cleanup_test`, and `_show_result` as applicable. `ERR_CODE` carries scenario status to the final result.

## Control Flow
It creates a fault_inject target with two queues, depth one, and 2 second delayed completions, starts a direct `dd` write, kills the daemon expecting `DEAD`, waits for dd, and requires dd to fail within less than five seconds.

## Dependencies
`test_common.sh`, root, `dd`, fault_inject target, and ublk daemon state reporting.

## Integration Points
It is listed in the ublk Makefile as a kselftest shell program and drives the `kublk` utility plus kernel ublk devices for one specific scenario.

## Risks
Timing is central: slow systems could exceed the five-second tolerance. The test intentionally kills the daemon and expects I/O failure.

## Test/Build Signals
Pass requires nonzero dd exit and elapsed time under five seconds. Unexpected dd success, slow failure, or bad daemon state fails.
