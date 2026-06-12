# Research: sources/linux/tools/testing/selftests/ublk/test_generic_16.sh

## Purpose
This shell test validates the `stop --safe` command for idle and busy ublk devices.

## Important APIs and Data Structures
The script uses shared helpers from `test_common.sh`, especially `_prep_test`, `_have_feature`, `_have_program`, `_create_backfile`, `_add_ublk_dev`, `_check_add_dev`, `_mkfs_mount_test`, `_cleanup_test`, and `_show_result` as applicable. `ERR_CODE` carries scenario status to the final result.

## Control Flow
It prepares a null test, skips without `SAFE_STOP_DEV`, creates an idle null device and requires `kublk stop --safe` to succeed, deletes it, then creates another device, keeps it open with background `dd`, and requires `stop --safe` to fail before killing dd and deleting the device.

## Dependencies
`test_common.sh`, root, null target, SAFE_STOP_DEV feature, `dd`, and udev settle.

## Integration Points
It is listed in the ublk Makefile as a kselftest shell program and drives the `kublk` utility plus kernel ublk devices for one specific scenario.

## Risks
The busy check depends on `dd` opening the device before the stop attempt. Race timing is handled with a short sleep but can be environment-sensitive.

## Test/Build Signals
Pass requires idle safe-stop success and busy safe-stop failure. Missing feature skips after cleanup; unexpected command results fail.
