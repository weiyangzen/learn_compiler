# Research: sources/linux/tools/testing/selftests/ublk/test_batch_03.sh

## Purpose
This shell test stresses batch I/O when there are more hardware queues than server threads.

## Important APIs and Data Structures
The script uses shared helpers from `test_common.sh`, especially `_prep_test`, `_have_feature`, `_have_program`, `_create_backfile`, `_add_ublk_dev`, `_check_add_dev`, `_mkfs_mount_test`, `_cleanup_test`, and `_show_result` as applicable. `ERR_CODE` carries scenario status to the final result.

## Control Flow
It requires `BATCH_IO` and `fio`, creates a 512 MiB backfile, adds a loop target with four queues and one thread, runs a four-job read/write fio workload, then cleans up.

## Dependencies
`test_common.sh`, `fio`, root, `kublk`, ublk batch support, and a temporary loop backfile.

## Integration Points
It is listed in the ublk Makefile as a kselftest shell program and drives the `kublk` utility plus kernel ublk devices for one specific scenario.

## Risks
The 1-thread/4-queue case relies on correct queue-to-thread batch mapping. Fio or cleanup timing can fail under resource pressure.

## Test/Build Signals
Pass is fio exit 0 followed by cleanup. Missing prerequisites skip; add or fio errors fail.
