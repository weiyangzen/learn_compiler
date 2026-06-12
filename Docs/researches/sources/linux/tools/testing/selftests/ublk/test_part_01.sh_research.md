# Research: sources/linux/tools/testing/selftests/ublk/test_part_01.sh

## Purpose
Tests the `UBLK_F_NO_AUTO_PART_SCAN` feature by comparing normal automatic partition discovery with explicit no-auto-scan behavior followed by manual reread.

## Important APIs/Data Structures
Defines `format_backing_file`, `test_auto_part_scan`, and `test_no_auto_part_scan`. Uses `sfdisk` to write a DOS partition table, `udevadm settle`, `blockdev --rereadpt`, device nodes `/dev/ublkbNp1` and `/dev/ublkbNp2`, plus `_have_feature` for `UBLK_F_NO_AUTO_PART_SCAN`.

## Control Flow
Skips if `sfdisk` or `blockdev` are missing or if the feature probe fails. It formats a backing file through a temporary ublk loop device, verifies default device creation exposes partitions, then verifies `--no_auto_part_scan` suppresses partitions until a manual `blockdev --rereadpt`.

## Dependencies
Sources `test_common.sh` from the same directory for `_prep_test`, `_cleanup_test`, `_add_ublk_dev`, `_check_add_dev`, backing-file setup, fio wrappers, feature probes, and result reporting. It interacts with `/dev/ublkb*`, sysfs ublk state, and external tools when noted. Requires `sfdisk`, `blockdev`, and `udevadm` behavior for partition device-node propagation.

## Integration Points
Connects ublk loop target creation options to the block partition scanning path and userspace device-node observation. It is a regression test for asynchronous partition scan control.

## Risks
Races with udev settling or stale partition nodes can cause false failures. The hard-coded partition layout assumes 256M backing size. Direct use of `/dev/ublkb*` partition node existence is environment-sensitive.

## Test/Build Signals
Executed through the ublk selftest harness. Success is the final `_show_result` status; missing tools or unsupported kernel features use `UBLK_SKIP_CODE`. These scripts generally require root privileges, the ublk control program, and a kernel with the target ublk feature enabled. Passing means default auto-scan creates two partition nodes and no-auto-scan delays those nodes until manual reread.
