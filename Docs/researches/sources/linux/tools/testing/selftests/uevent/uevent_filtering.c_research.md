# Research: sources/linux/tools/testing/selftests/uevent/uevent_filtering.c

## Purpose
Tests kobject uevent delivery filtering across combinations of user and network namespaces using `/sys/devices/virtual/mem/full/uevent` as a trigger source.

## Important APIs/Data Structures
Key helpers are `read_nointr`, `write_nointr`, `wait_for_pid`, `uevent_listener`, `trigger_uevent`, `set_death_signal`, `do_test`, and `signal_handler`. Uses netlink `NETLINK_KOBJECT_UEVENT`, eventfd synchronization, `unshare(CLONE_NEWUSER/CLONE_NEWNET)`, `sigtimedwait`, and kselftest `TEST(uevent_filtering)`.

## Control Flow
The test requires root and the `/sys/.../full/uevent` trigger file. For each namespace scenario, it forks a child listener, optionally unshares namespaces before or after binding the uevent socket, synchronizes via eventfd, triggers ten add uevents, then expects either child exit after receiving a matching event or timeout/termination when no event should arrive.

## Dependencies
Depends on Linux netlink uevent support, namespace support, signal semantics, `/dev/full` sysfs uevent trigger, and `kselftest_harness.h`.

## Integration Points
Validates kernel uevent filtering rules against kselftest infrastructure and namespace isolation behavior. It distinguishes kernel-generated uevents from libudev messages by payload prefix.

## Risks
Timing uses a fixed two-second timeout and can be noisy under heavy load. Reusing one eventfd across repeated tests after close is suspicious because `do_test` closes the child-side descriptor. Namespace permissions and rootless restrictions can force skips or failures.

## Test/Build Signals
Builds as `uevent_filtering`; runtime pass means all seven namespace scenarios match expected delivery/non-delivery behavior.
