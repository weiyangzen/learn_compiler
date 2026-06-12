# Research: sources/linux/tools/testing/selftests/ublk/test_generic_08.sh

## Purpose
This shell test validates `UBLK_F_AUTO_BUF_REG` using loop and stripe targets.

## Important APIs and Data Structures
The script uses shared helpers from `test_common.sh`, especially `_prep_test`, `_have_feature`, `_have_program`, `_create_backfile`, `_add_ublk_dev`, `_check_add_dev`, `_mkfs_mount_test`, `_cleanup_test`, and `_show_result` as applicable. `ERR_CODE` carries scenario status to the final result.

## Control Flow
It skips without `AUTO_BUF_REG`, creates two 256 MiB backfiles, adds an auto-zc loop device and runs mkfs/mount, then adds an auto-zc stripe device over both files and runs mkfs/mount.

## Dependencies
`test_common.sh`, root, auto buffer registration feature, loop and stripe targets, ext4 tools, mount, and temporary backfiles.

## Integration Points
It is listed in the ublk Makefile as a kselftest shell program and drives the `kublk` utility plus kernel ublk devices for one specific scenario.

## Risks
The two target paths exercise different buffer handling. Filesystem failures can be environmental. Stripe requires both backing files and target support.

## Test/Build Signals
Both filesystem smoke tests must succeed. Missing feature skips; add or mount failures fail.
