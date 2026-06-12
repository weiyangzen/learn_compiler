# Research: sources/linux/tools/testing/selftests/ublk/test_stripe_04.sh

## Purpose
Verifies the ublk stripe zero-copy filesystem mount test. The script is intentionally small and focuses on one target/mode combination: `-t stripe -z -q 2`.

## Important APIs/Data Structures
Uses the shared ublk shell harness APIs `_prep_test`, `_create_backfile` where needed, `_add_ublk_dev`, `_check_add_dev`, `runs`, `_cleanup_test`, and `_show_result`. The main data object is `dev_id`, the ublk numeric device identifier used to address `/dev/ublkb$dev_id`.

## Control Flow
Initializes `ERR_CODE`, optionally skips when `None` is unavailable, prepares the `stripe` test, creates two 256M backing files, adds the ublk device with `-t stripe -z -q 2`, checks creation, runs `_mkfs_mount_test` over zero-copy striped storage, stores the command status, cleans up, and reports the result.

## Dependencies
Sources `test_common.sh` from the same directory for `_prep_test`, `_cleanup_test`, `_add_ublk_dev`, `_check_add_dev`, backing-file setup, fio wrappers, feature probes, and result reporting. It interacts with `/dev/ublkb*`, sysfs ublk state, and external tools when noted. Requires filesystem formatting/mount support through shared harness helpers.

## Integration Points
Provides coverage for the `stripe` target in one transport mode and plugs into the broader ublk kselftest matrix. It validates that the created `/dev/ublkb*` device can support either raw verified I/O or filesystem lifecycle operations.

## Risks
The script delegates most validation to shared harness helpers, so failures may need correlation with `test_common.sh` behavior. It assumes the backing size and device mode are sufficient for the fixed workload and that cleanup can remove the device after any failure.

## Test/Build Signals
Executed through the ublk selftest harness. Success is the final `_show_result` status; missing tools or unsupported kernel features use `UBLK_SKIP_CODE`. These scripts generally require root privileges, the ublk control program, and a kernel with the target ublk feature enabled.
