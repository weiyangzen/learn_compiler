# Research: sources/linux/tools/testing/selftests/filesystems/statmount/Makefile

## Purpose
This Makefile builds selftests for `statmount()` and `listmount()`.

## Important APIs/Data Structures
It declares generated programs `statmount_test`, `statmount_test_ns`, and `listmount_test`, adds kernel/tools includes, and links libcap.

## Control Flow
`../../lib.mk` provides standard selftest build rules. `statmount_test_ns` links against `../utils.c`.

## Dependencies
It depends on libcap, current kernel mount headers, the shared kselftest make infrastructure, and local namespace utilities.

## Integration Points
The generated binaries exercise syscall wrappers defined in `statmount.h` and namespace helpers from `utils.c`.

## Risks
Build does not guarantee runtime syscall availability; each test checks and skips/fails as appropriate.

## Test/Build Signals
Successful build emits three test binaries. Runtime success is reported through kselftest output and process exit status.
