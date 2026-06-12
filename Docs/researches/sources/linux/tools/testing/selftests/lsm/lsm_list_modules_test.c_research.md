# Research: sources/linux/tools/testing/selftests/lsm/lsm_list_modules_test.c

## Purpose
This test validates the `lsm_list_modules()` syscall, including invalid pointer handling, buffer sizing, flag validation, and ordering/name consistency with `/sys/kernel/security/lsm`.

## Important APIs/Data Structures
The test allocates a page-sized `__u64` ID array and a page-sized sysfs string buffer. It maps returned IDs such as `LSM_ID_CAPABILITY`, `SELINUX`, `SMACK`, `TOMOYO`, `APPARMOR`, `YAMA`, `LANDLOCK`, `IMA`, `EVM`, and `IPE` to expected names.

## Control Flow
Separate harness tests pass null `size`, null `ids`, too-small size, and invalid flags, then assert expected errno values. The correctness test reads the sysfs LSM list, calls `lsm_list_modules()`, walks returned IDs, converts each ID to a name, and checks it matches the comma-separated sysfs order by advancing a pointer past each name and separator.

## Dependencies
The test depends on the LSM list syscall, securityfs mounted at `/sys/kernel/security`, kernel UAPI LSM IDs, and kselftest harness infrastructure.

## Integration Points
It supplies the active-LSM ID list used conceptually by the get/set attr tests and verifies syscall/sysfs agreement. The shared `read_sysfs_lsms()` helper provides the sysfs oracle.

## Risks
Adding new LSM IDs requires updating the switch; otherwise the test maps unknown IDs to `INVALID` and fails. The pointer advance assumes sysfs names are comma-separated with one delimiter byte after each name.

## Test/Build Signals
Pass means syscall count/order agrees with sysfs. Expected invalid-input errors are `EFAULT`, `E2BIG`, and `EINVAL`. Failure indicates ABI mismatch, unknown LSM IDs, or securityfs read issues.
