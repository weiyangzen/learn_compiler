# Research: sources/linux/tools/testing/selftests/filesystems/empty_mntns/Makefile

## Purpose
Build rules for empty mount namespace and overmount/chroot selftests.

## Important APIs/Data Structures
Adds kernel and tools includes, links `-lcap`, builds `empty_mntns_test`, `overmount_chroot_test`, and `clone3_empty_mntns_test`, and declares each depends on `../utils.c`.

## Control Flow
Kselftest compiles the three C harnesses with shared filesystem utility code.

## Dependencies
Requires libcap, kernel headers, tools includes, and statmount/listmount wrapper support.

## Integration Points
Registers the empty mount namespace test group under filesystem selftests.

## Risks
Runtime depends on new kernel namespace flags and mount APIs, so older kernels will skip or fail depending on detection paths.

## Test/Build Signals
Successful build produces three binaries; runtime status is per harness.
