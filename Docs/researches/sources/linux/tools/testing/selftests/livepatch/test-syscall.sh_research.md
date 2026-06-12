# Research: sources/linux/tools/testing/selftests/livepatch/test-syscall.sh

## Purpose
Stress-tests livepatching the `getpid` syscall while many user tasks repeatedly call it, then verifies all listed tasks transition to patched state.

## Important APIs/Data Structures
Uses helper binary `test_klp-call_getpid`, livepatch module `test_klp_syscall`, module parameter `klp_pids`, and sysfs counter `$SYSFS_KERNEL_DIR/test_klp_syscall/npids`.

## Control Flow
The script starts up to 128 background helper processes, passes their PIDs to the livepatch module, waits until the module reports zero pending PIDs, kills helpers, disables/unloads the patch, and checks dmesg.

## Dependencies
Depends on CPU count, background process management, syscall livepatch module, and sysfs counter creation.

## Integration Points
Pairs with `test_klp-call_getpid.c` and `test_modules/test_klp_syscall.c`.

## Risks
Hung helpers or missed transitions can stall until harness retry timeout. PID array sizing in the module is tied to `NR_CPUS`, while the script caps helper count.

## Test/Build Signals
Success is `npids` reaching `0`, a logged remaining count of `0`, clean helper termination, and exact livepatch transition dmesg.
