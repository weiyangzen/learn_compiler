# Research: sources/linux/tools/testing/selftests/ublk/test_batch_01.sh

## Purpose
This shell test exercises basic `UBLK_F_BATCH_IO` functionality for loop and stripe targets.

## Important APIs and Data Structures
The script uses shared helpers from `test_common.sh`, especially `_prep_test`, `_have_feature`, `_have_program`, `_create_backfile`, `_add_ublk_dev`, `_check_add_dev`, `_mkfs_mount_test`, `_cleanup_test`, and `_show_result` as applicable. `ERR_CODE` carries scenario status to the final result.

## Control Flow
It skips if the `BATCH_IO` feature is absent, prepares the test environment, creates two 256 MiB backfiles, adds a batch loop device and runs an ext4 mkfs/mount test, then adds a batch stripe device with auto-zc and runs the same filesystem smoke test.

## Dependencies
`test_common.sh`, root privileges, `kublk`, `ublk_drv`, batch feature support, ext4 mkfs/mount tools, and temporary backing files.

## Integration Points
It is listed in the ublk Makefile as a kselftest shell program and drives the `kublk` utility plus kernel ublk devices for one specific scenario.

## Risks
Filesystem operations can fail for unrelated mkfs/mount/environment reasons. Stripe coverage also depends on auto-zc support through `kublk` command-line compatibility.

## Test/Build Signals
Pass is `_show_result` with exit 0 after both mkfs/mount checks. Missing batch feature exits skip code 4; add or filesystem failures exit nonzero.
