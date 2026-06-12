# Research: sources/linux/tools/testing/selftests/ublk/test_generic_13.sh

## Purpose
This shell test verifies that `kublk features` knows names for every kernel ublk feature bit it reports.

## Important APIs and Data Structures
The script uses shared helpers from `test_common.sh`, especially `_prep_test`, `_have_feature`, `_have_program`, `_create_backfile`, `_add_ublk_dev`, `_check_add_dev`, `_mkfs_mount_test`, `_cleanup_test`, and `_show_result` as applicable. `ERR_CODE` carries scenario status to the final result.

## Control Flow
It prepares a null test environment, runs `${UBLK_PROG} features`, and fails if the output contains `unknown`, indicating `feat_map` in `kublk.c` is stale for the running kernel.

## Dependencies
`test_common.sh`, root, `kublk features`, `/dev/ublk-control`, and a kernel with feature reporting.

## Integration Points
It is listed in the ublk Makefile as a kselftest shell program and drives the `kublk` utility plus kernel ublk devices for one specific scenario.

## Risks
Running an older test suite against a newer kernel with new feature bits is expected to fail. It does not create a device.

## Test/Build Signals
No `unknown` string passes. Any unknown feature sets exit 255; setup/control failures surface through helper behavior.
