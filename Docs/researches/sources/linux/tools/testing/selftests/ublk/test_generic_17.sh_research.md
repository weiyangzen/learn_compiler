# Research: sources/linux/tools/testing/selftests/ublk/test_generic_17.sh

## Purpose
This shell test verifies teardown after an incomplete recovery attempt where the replacement ublk server dies during fetch.

## Important APIs and Data Structures
The script uses shared helpers from `test_common.sh`, especially `_prep_test`, `_have_feature`, `_have_program`, `_create_backfile`, `_add_ublk_dev`, `_check_add_dev`, `_mkfs_mount_test`, `_cleanup_test`, and `_show_result` as applicable. `ERR_CODE` carries scenario status to the final result.

## Control Flow
It creates a recoverable fault_inject device, kills the daemon expecting `QUIESCED`, runs `kublk recover` in foreground with `--die_during_fetch 1`, expects SIGKILL exit code 137, then deletes the device to ensure teardown completes.

## Dependencies
`test_common.sh`, root, fault_inject target, user recovery support, daemon state reporting, and foreground `kublk recover`.

## Integration Points
It is listed in the ublk Makefile as a kselftest shell program and drives the `kublk` utility plus kernel ublk devices for one specific scenario.

## Risks
The test intentionally kills the recovery server and relies on exact shell exit code 137. If teardown hangs, deletion or the harness will time out.

## Test/Build Signals
Pass requires QUIESCED state, recover exit 137, and successful delete. Any other state, exit code, or cleanup failure fails.
