# Research: sources/linux/tools/testing/selftests/ublk/test_generic_03.sh

## Purpose
This shell test verifies sysfs DMA and segment limits advertised by a zero-copy null ublk device.

## Important APIs and Data Structures
The script uses shared helpers from `test_common.sh`, especially `_prep_test`, `_have_feature`, `_have_program`, `_create_backfile`, `_add_ublk_dev`, `_check_add_dev`, `_mkfs_mount_test`, `_cleanup_test`, and `_show_result` as applicable. `ERR_CODE` carries scenario status to the final result.

## Control Flow
It adds a null target with `-z`, reads `/sys/block/ublkbN/queue/dma_alignment`, `max_segments`, and `max_segment_size`, and compares them to 4095, 32, and 32768.

## Dependencies
`test_common.sh`, root, zero-copy feature support via `_add_ublk_dev`, sysfs block queue attributes, and the null target.

## Integration Points
It is listed in the ublk Makefile as a kselftest shell program and drives the `kublk` utility plus kernel ublk devices for one specific scenario.

## Risks
Expected constants are tied to `null.c` target parameters. Older kernels or changed queue-limit defaults can fail even if device creation succeeds.

## Test/Build Signals
Matching sysfs values pass. Device add failure skips/fails through helper behavior; any mismatch sets exit 255.
