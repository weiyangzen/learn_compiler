# Research: sources/linux/tools/testing/selftests/ublk/test_integrity_01.sh

## Purpose
Validates ublk integrity metadata advertisement for null devices without doing end-to-end data I/O. It checks metadata-only mode, integrity-capable IP checksum mode, T10-DIF reference-tag mode, and NVMe CRC64 tuple/tag sizing.

## Important APIs/Data Structures
Defines `_check_value` as a local assertion helper plus `_test_metadata_only`, `_test_integrity_capable_ip`, `_test_integrity_reftag_t10dif`, and `_test_nvme_csum`. Uses `_get_metadata_size` and sysfs attributes under `/sys/block/ublkb$dev_id/integrity/` including `device_is_integrity_capable`, `format`, `protection_interval_bytes`, and `tag_size`.

## Control Flow
Initializes `ERR_CODE`, prepares a null-target integrity test, creates four separate ublk null devices with different integrity options, compares exported metadata values against expected constants, deletes each device, then reports the accumulated result.

## Dependencies
Sources `test_common.sh` from the same directory for `_prep_test`, `_cleanup_test`, `_add_ublk_dev`, `_check_add_dev`, backing-file setup, fio wrappers, feature probes, and result reporting. It interacts with `/dev/ublkb*`, sysfs ublk state, and external tools when noted.

## Integration Points
Exercises ublk userspace options such as `--metadata_size`, `--pi_offset`, `--csum_type`, `--integrity_capable`, `--integrity_reftag`, `--tag_size`, and `--no_auto_part_scan`, and validates the block integrity sysfs contract exposed by the kernel.

## Risks
The test is sensitive to exact sysfs formatting and expected integrity names. If device deletion is skipped after a failed assertion, later tests can be affected by leftover ublk devices. It assumes logical block protection interval remains 512 bytes.

## Test/Build Signals
Executed through the ublk selftest harness. Success is the final `_show_result` status; missing tools or unsupported kernel features use `UBLK_SKIP_CODE`. These scripts generally require root privileges, the ublk control program, and a kernel with the target ublk feature enabled.
