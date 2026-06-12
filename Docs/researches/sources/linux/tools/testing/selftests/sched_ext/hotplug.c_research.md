# Research: sources/linux/tools/testing/selftests/sched_ext/hotplug.c

## Purpose
User-space sched_ext test for CPU hotplug exit behavior with and without scheduler hotplug callbacks.

## Important APIs/Data Structures
Uses generated `hotplug` skeleton, helpers from `scx/common.h` such as CPU online state and hotplug sequence, constants from `hotplug_test.h`, UEI macros, and `struct scx_test`.

## Control Flow
Setup skips if hotplug control is unavailable. The test opens/loads a scheduler variant, attaches it, triggers CPU online or offline transitions, waits for UEI exit, validates expected exit kind and restart code, then restores/destroys state. It also tests attach behavior during hotplug sequence changes.

## Dependencies
Depends on libbpf, sched_ext user helpers, CPU hotplug sysfs/control support, generated skeleton, and root-like privileges.

## Integration Points
Registered as `hotplug` in the sched_ext runner and paired with `hotplug.bpf.c`.

## Risks
Hotplug tests are environment-sensitive: systems may disallow CPU offline, have too few CPUs, or race with unrelated hotplug activity.

## Test/Build Signals
Pass is all hotplug scenarios returning `SCX_TEST_PASS`; unsupported hotplug environment returns skip.
