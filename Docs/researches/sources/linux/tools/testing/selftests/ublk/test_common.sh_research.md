# Research: sources/linux/tools/testing/selftests/ublk/test_common.sh

## Purpose
This shared shell library provides environment setup, feature detection, ublk device lifecycle helpers, backfile/tempfile management, fio workloads, recovery/daemon-kill flows, and result reporting for ublk shell tests.

## Important APIs and Data Structures
Important functions include `_have_program()`, `_ublk_sleep()`, `_get_disk_dev_t()`, `_get_disk_size()`, `_run_fio_verify_io()`, `_create_backfile()`, `_mkfs_mount_test()`, `_prep_test()`, `_cleanup_test()`, `_have_feature()`, `_create_ublk_dev()`, `_add_ublk_dev()`, `_recover_ublk_dev()`, `__ublk_quiesce_dev()`, `__ublk_kill_daemon()`, `_ublk_del_dev()`, `run_io_and_remove()`, `run_io_and_kill_daemon()`, `run_io_and_recover()`, and `_get_metadata_size()`. It exports `UBLK_PROG`, result flags, and `UBLK_BACKFILES`.

## Control Flow
A test sources the file, calls `_prep_test()` to check root, load `ublk_drv`, create a temporary directory, and log start. Device helpers call `kublk add`/`recover`, parse `dev id`, track created IDs, and optionally wait for udev. Cleanup deletes tracked devices, removes files, and logs completion. Workload helpers run fio while deleting, killing, quiescing, or recovering devices.

## Dependencies
It depends on bash arrays, root privileges, `modprobe`, `/dev/kmsg`, `mktemp`, `realpath`, `udevadm`, `lsblk`, `fio` for workload helpers, `metadata_size`, and the local `kublk` binary.

## Integration Points
Every listed ublk shell test sources this file. It centralizes kselftest skip code 4, common output conventions, and the device tracking file `.ublk_devs`.

## Risks
Because it owns cleanup, failures before `_cleanup_test()` can leave ublk devices or temp files. It uses `sed -i` to update tracking state and writes to `/dev/kmsg`. Some helpers call `exit` directly and must not be used from subshells.

## Test/Build Signals
Successful consumers end with `_show_result TID 0`. Missing root exits skip. Helper failures usually return 255 or skip code 4, and tracked devices should be removed during cleanup.
