# Research: sources/linux/tools/testing/selftests/livepatch/test-sysfs.sh

## Purpose
Validates livepatch sysfs files, permissions, values, object patched state, replace flag, and stack ordering.

## Important APIs/Data Structures
Uses `check_sysfs_rights`, `check_sysfs_value`, and modules `test_klp_livepatch`, `test_klp_callbacks_demo`, `test_klp_atomic_replace`, and `test_klp_syscall`.

## Control Flow
The script loads livepatches and checks sysfs entries such as `enabled`, `force`, `replace`, `stack_order`, `transition`, and object `patched`. It then loads/unloads target modules to observe object state and verifies stack order renumbering after middle patch removal.

## Dependencies
Depends on livepatch sysfs layout under `/sys/kernel/livepatch` and exact stat permission strings.

## Integration Points
Connects livepatch core sysfs ABI to module load/unload behavior and callback demo modules.

## Risks
Sysfs permission or layout changes require coordinated test updates. Stack-order expectations depend on livepatch ordering semantics.

## Test/Build Signals
Success is all sysfs permission/value checks passing and exact dmesg for transition operations.
