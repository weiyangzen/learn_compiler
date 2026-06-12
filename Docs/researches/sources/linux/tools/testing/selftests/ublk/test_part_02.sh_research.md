# Research: sources/linux/tools/testing/selftests/ublk/test_part_02.sh

## Purpose
Verifies that async partition scanning does not hang ublk teardown or daemon-death state transitions when target I/O is intentionally delayed.

## Important APIs/Data Structures
Defines `_test_partition_scan_no_hang`. Uses `_add_ublk_dev_no_settle` with the `fault_inject` target, `--delay_us 60000000`, `_get_ublk_daemon_pid`, `__ublk_kill_daemon`, `_ublk_sleep`, and `_ublk_del_dev`.

## Control Flow
Prepares a partition-scan test, creates a delayed fault-inject device without waiting for udev settle, sleeps briefly for async partition scan to issue I/O, kills the daemon, checks whether state becomes `DEAD` without recovery or `QUIESCED` with recovery, then deletes the device.

## Dependencies
Sources `test_common.sh` from the same directory for `_prep_test`, `_cleanup_test`, `_add_ublk_dev`, `_check_add_dev`, backing-file setup, fio wrappers, feature probes, and result reporting. It interacts with `/dev/ublkb*`, sysfs ublk state, and external tools when noted.

## Integration Points
Exercises interaction between ublk async partition scan work, target delay injection, daemon failure handling, and recovery-state machinery.

## Risks
Timing is central: if the sleep is too short or too long, it may miss the intended blocked scan window. A 60-second injected delay can make failures costly. The unused `daemon_pid` assignment suggests the helper manages kill details internally.

## Test/Build Signals
Executed through the ublk selftest harness. Success is the final `_show_result` status; missing tools or unsupported kernel features use `UBLK_SKIP_CODE`. These scripts generally require root privileges, the ublk control program, and a kernel with the target ublk feature enabled. Passing prints state-transition messages and finishes without hanging during add, daemon kill, or delete.
