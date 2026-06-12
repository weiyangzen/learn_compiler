# Research: sources/linux/tools/testing/selftests/ublk/test_batch_02.sh

## Purpose
This shell test stresses batch I/O when there are more server threads than hardware queues.

## Important APIs and Data Structures
The script uses shared helpers from `test_common.sh`, especially `_prep_test`, `_have_feature`, `_have_program`, `_create_backfile`, `_add_ublk_dev`, `_check_add_dev`, `_mkfs_mount_test`, `_cleanup_test`, and `_show_result` as applicable. `ERR_CODE` carries scenario status to the final result.

## Control Flow
It requires `BATCH_IO` and `fio`, creates a 512 MiB backfile, adds a loop target with one queue and four threads, runs a four-job read/write fio workload, then cleans up.

## Dependencies
`test_common.sh`, `fio`, root, `kublk`, ublk batch support, and a temporary loop backfile.

## Integration Points
It is listed in the ublk Makefile as a kselftest shell program and drives the `kublk` utility plus kernel ublk devices for one specific scenario.

## Risks
The 4-thread/1-queue topology depends on batch mapping support. Fio failures may reflect environment or device setup rather than only kernel behavior.

## Test/Build Signals
Fio exit 0 yields pass. Missing feature/program skips; add failure or fio nonzero fails.
