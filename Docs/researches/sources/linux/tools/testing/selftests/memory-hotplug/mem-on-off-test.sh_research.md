# Research: sources/linux/tools/testing/selftests/memory-hotplug/mem-on-off-test.sh

## Purpose
This shell test exercises memory hotplug online/offline transitions and optional notifier error-injection paths. It verifies that removable memory blocks can be cycled and that injected notifier failures prevent state changes as expected.

## Important APIs/Data Structures
It discovers sysfs with `mount -t sysfs`, scans `$SYSFS/devices/system/memory/memory*/{removable,state}`, writes `online`/`offline` to state files, and optionally uses debugfs `notifier-error-inject/memory/actions/MEM_GOING_ONLINE|OFFLINE/error`. Options control injected errno (`-e`), notifier priority (`-p`), and percentage ratio (`-r`).

## Control Flow
After root/sysfs/hotplug prerequisites, the script onlines all offline removable memory, offlines a target percentage of online removable memory, then onlines everything again. It loads `memory-notifier-error-inject`, randomly offlines some memory, injects online failure and expects online attempts to fail, clears it, injects offline failure and expects offline attempts to fail, unloads the module, restores all memory online, and exits accumulated status.

## Dependencies
It requires root, sysfs, removable memory blocks, `bc`, debugfs for extra tests, and the `memory-notifier-error-inject` module for error-injection coverage.

## Integration Points
Registered by the memory-hotplug Makefile, it validates kernel memory block state transitions and notifier rollback behavior through public sysfs/debugfs interfaces.

## Risks
The script changes real memory block state and can fail because blocks are busy rather than because of kernel regressions. Extra-test prerequisite failures exit with the current `retval`, which may be zero, effectively ending without marking skip. Random selection makes some coverage non-deterministic.

## Test/Build Signals
Skip code 4 is used for missing root/sysfs/hotplug prerequisites. Pass is exit 0 after restoring memory online. Failures print unexpected success/failure or state mismatch messages and exit nonzero.
