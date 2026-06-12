# Research: sources/linux/tools/testing/selftests/ublk/test_generic_09.sh

## Purpose
This shell test exercises auto buffer registration fallback on the null target with fio.

## Important APIs and Data Structures
The script uses shared helpers from `test_common.sh`, especially `_prep_test`, `_have_feature`, `_have_program`, `_create_backfile`, `_add_ublk_dev`, `_check_add_dev`, `_mkfs_mount_test`, `_cleanup_test`, and `_show_result` as applicable. `ERR_CODE` carries scenario status to the final result.

## Control Flow
It requires `AUTO_BUF_REG` and `fio`, adds a null device with zero-copy, auto-zc, and auto-zc fallback enabled, runs a 256 MiB read/write fio workload, then cleans up.

## Dependencies
`test_common.sh`, `fio`, root, null target, zero-copy and auto-zc kernel features.

## Integration Points
It is listed in the ublk Makefile as a kselftest shell program and drives the `kublk` utility plus kernel ublk devices for one specific scenario.

## Risks
The target deliberately returns an invalid buffer index in fallback mode, so behavior depends on kernel fallback handling. Fio only validates workload completion, not data persistence.

## Test/Build Signals
Fio exit 0 passes. Missing feature or fio skips; add or fio failure fails.
