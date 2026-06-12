# Research: sources/linux/tools/testing/selftests/ublk/test_integrity_03.sh

## Purpose
Tests automatic end-to-end integrity failure handling for a ublk loop device using NVMe CRC metadata without explicit fio PI options.

## Important APIs/Data Structures
Defines `_test_fill_and_verify`, `_test_corrupted_reftag`, and `_test_corrupted_data`. Uses `_create_backfile`, `_add_ublk_dev`, `fio` with the `libaio` engine, and `dd` to overwrite metadata or data sectors.

## Control Flow
Requires `fio`, prepares a loop integrity test, creates data and metadata files, adds a loop device with `--integrity_capable --integrity_reftag --metadata_size 64 --pi_offset 48 --csum_type nvme`, runs fio fill/verify, corrupts six bytes of metadata reference-tag area, restores it, then corrupts data and expects read errors.

## Dependencies
Sources `test_common.sh` from the same directory for `_prep_test`, `_cleanup_test`, `_add_ublk_dev`, `_check_add_dev`, backing-file setup, fio wrappers, feature probes, and result reporting. It interacts with `/dev/ublkb*`, sysfs ublk state, and external tools when noted. Requires `fio`, `dd`, and a kernel/userspace ublk combination supporting NVMe integrity metadata.

## Integration Points
Covers ublk loop, backing metadata, and fio block I/O when integrity checking is handled by the device/kernel path rather than fio PI arguments. It checks the user-visible read error text for corrupted reads.

## Risks
The expected error text is generic errno wording and can vary by libc, fio, or kernel path. Metadata offset assumptions are tightly coupled to the tuple layout. Using `libaio` may behave differently on systems with restricted direct I/O.

## Test/Build Signals
Executed through the ublk selftest harness. Success is the final `_show_result` status; missing tools or unsupported kernel features use `UBLK_SKIP_CODE`. These scripts generally require root privileges, the ublk control program, and a kernel with the target ublk feature enabled. Passing requires fill/verify success followed by expected read failure after each intentional corruption.
