# Research: sources/linux/tools/testing/selftests/drivers/net/netdevsim/psample.sh

## Purpose
This test checks the psample module integration provided by netdevsim. Netdevsim periodically generates sampled packets, and the script verifies enable/disable behavior, group-number updates, and sample metadata fields.

## Important APIs/data structures
Important globals are `DEV_ADDR=1337`, `DEV`, `PSAMPLE_DIR`, `CAPTURE_FILE`, and `DEVLINK_DEV`. Local helpers are `psample_capture`, `psample_enable_test`, `psample_group_num_test`, and `psample_md_test`.

## Control flow
Setup creates one netdevsim port, adds namespace `testns1`, and reloads the devlink instance there. Tests enable sampling through debugfs, run `timeout 2 ip netns exec testns1 psample` into a temp file, and grep for expected group, ifindex, traffic-class, occupancy, and latency fields. Cleanup disables by removing the device and namespace.

## Dependencies
It requires the external `psample` command, `devlink`, `ip netns`, netdevsim debugfs, and forwarding libraries including `devlink_lib.sh`.

## Integration points
It validates kernel psample netlink output as observed by the userspace `psample` tool, using netdevsim debugfs fields to control generated metadata.

## Risks
Capture windows are short and rely on periodic sample generation. Group number changes intentionally take effect only after disable/enable, so test ordering is important.

## Test/build signals
Three named tests are run by `tests_run`; missing `psample` is handled by `require_command`. Failures are reported through `check_err`/`check_fail` and `EXIT_STATUS`.
