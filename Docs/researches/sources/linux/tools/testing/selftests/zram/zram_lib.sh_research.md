# Research: sources/linux/tools/testing/selftests/zram/zram_lib.sh

## Purpose
Provides shared shell functions for zram selftests, including prerequisite checks, module/device setup, configuration, filesystem, swap, mount, and cleanup operations.

## Important APIs/Data Structures
Defines `check_prereqs()`, `kernel_gte()`, `zram_cleanup()`, `zram_load()`, `zram_max_streams()`, `zram_compress_alg()`, `zram_set_disksizes()`, `zram_set_memlimit()`, `zram_makeswap()`, `zram_swapoff()`, `zram_makefs()`, and `zram_mount()`.

## Control Flow
Test scripts source the library, call prerequisite/setup helpers, configure sysfs attributes per device, run workload helpers, and register cleanup to reset zram state.

## Dependencies
Depends on shell utilities, `modprobe`/sysfs zram controls, block-device tools, mount/swap commands, and root privileges.

## Integration Points
Centralizes zram selftest mechanics for `zram.sh`, `zram01.sh`, and `zram02.sh`.

## Risks
Error handling must avoid leaving active mounts or swap; sysfs attribute names and module behavior can vary across kernels.

## Test/Build Signals
Successful use is visible through scenario scripts completing setup, workload, and cleanup without nonzero command failures.
