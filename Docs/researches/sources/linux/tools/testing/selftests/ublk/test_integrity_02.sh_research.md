# Research: sources/linux/tools/testing/selftests/ublk/test_integrity_02.sh

## Purpose
Runs an end-to-end ublk loop integrity test using separate data and metadata backing files, then deliberately corrupts metadata/data/app-tag state to verify fio and ublk report protection errors.

## Important APIs/Data Structures
Local helpers `_setup_device`, `_test_fill_and_verify`, `_test_corrupted_reftag`, `_test_corrupted_data`, and `_test_bad_apptag`. Uses `fio` integrity options `--md_per_io_size`, `--pi_act`, and `--pi_chk`, `dd` for direct backing-file corruption, and grep checks for expected error strings.

## Control Flow
Skips when `fio` is missing or older than `fio-3.42`. Creates 256M data and 32M metadata files, adds a loop ublk device with T10-DIF metadata at offset 56, fills and verifies data, corrupts the reference tag, restores it, corrupts data, then verifies an application-tag mismatch path.

## Dependencies
Sources `test_common.sh` from the same directory for `_prep_test`, `_cleanup_test`, `_add_ublk_dev`, `_check_add_dev`, backing-file setup, fio wrappers, feature probes, and result reporting. It interacts with `/dev/ublkb*`, sysfs ublk state, and external tools when noted. Requires `fio` with the protection-information behavior introduced for this test and `dd` from coreutils.

## Integration Points
Integrates ublk loop target integrity plumbing with fio protection-information generation/checking and direct backing-file mutation. The expected errors validate that protection failures propagate through the ublk loop target to userspace I/O.

## Risks
Expected fio stderr strings are brittle across fio/kernel wording changes. The test assumes exact metadata layout math and can leave temporary stderr files if interrupted. Corrupting backing files directly depends on write ordering and direct/dsync semantics.

## Test/Build Signals
Executed through the ublk selftest harness. Success is the final `_show_result` status; missing tools or unsupported kernel features use `UBLK_SKIP_CODE`. These scripts generally require root privileges, the ublk control program, and a kernel with the target ublk feature enabled. A passing run requires fio fill/read phases to succeed before corruption tests and fail with the expected diagnostic after corruption.
