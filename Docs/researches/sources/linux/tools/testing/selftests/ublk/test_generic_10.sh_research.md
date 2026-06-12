# Research: sources/linux/tools/testing/selftests/ublk/test_generic_10.sh

## Purpose
This shell test verifies online ublk device size updates.

## Important APIs and Data Structures
The script uses shared helpers from `test_common.sh`, especially `_prep_test`, `_have_feature`, `_have_program`, `_create_backfile`, `_add_ublk_dev`, `_check_add_dev`, `_mkfs_mount_test`, `_cleanup_test`, and `_show_result` as applicable. `ERR_CODE` carries scenario status to the final result.

## Control Flow
It skips without `UPDATE_SIZE`, creates a null device, reads its size with `lsblk`, halves it, calls `kublk update_size -n DEV -s SIZE`, then checks that `lsblk` reports the new size.

## Dependencies
`test_common.sh`, root, null target, `lsblk`, and kernel update-size feature.

## Integration Points
It is listed in the ublk Makefile as a kselftest shell program and drives the `kublk` utility plus kernel ublk devices for one specific scenario.

## Risks
Size comparison assumes `lsblk -b -o SIZE -n` observes the updated value promptly. Alignment validation is handled by `kublk`.

## Test/Build Signals
Pass requires successful update command and exact size readback. Missing feature skips; command failure or mismatch fails.
