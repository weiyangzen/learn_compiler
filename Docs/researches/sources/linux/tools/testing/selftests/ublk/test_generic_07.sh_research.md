# Research: sources/linux/tools/testing/selftests/ublk/test_generic_07.sh

## Purpose
This shell test exercises the `UBLK_F_NEED_GET_DATA` data path on a loop-backed ublk device.

## Important APIs and Data Structures
The script uses shared helpers from `test_common.sh`, especially `_prep_test`, `_have_feature`, `_have_program`, `_create_backfile`, `_add_ublk_dev`, `_check_add_dev`, `_mkfs_mount_test`, `_cleanup_test`, and `_show_result` as applicable. `ERR_CODE` carries scenario status to the final result.

## Control Flow
It requires fio, creates a 256 MiB backfile, adds a loop target with `-g`, runs crc32c verify fio over the whole device, and if that succeeds runs an ext4 mkfs/mount smoke test.

## Dependencies
`test_common.sh`, `fio`, root, loop target, backfile storage, mkfs.ext4, mount, and the kernel NEED_GET_DATA feature.

## Integration Points
It is listed in the ublk Makefile as a kselftest shell program and drives the `kublk` utility plus kernel ublk devices for one specific scenario.

## Risks
Data verification and filesystem formatting both depend on stable temporary storage. The test assumes `-g` is accepted by `kublk` and kernel feature support.

## Test/Build Signals
Fio verify plus mkfs/mount success pass. Missing fio skips; add, verify, or filesystem errors fail.
