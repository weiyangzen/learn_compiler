# Research: sources/linux/tools/testing/selftests/lsm/Makefile

## Purpose
This Makefile builds the Linux Security Module syscall selftests for listing modules and getting/setting process security attributes.

## Important APIs/Data Structures
It sets `CFLAGS += -Wall -O2 $(KHDR_INCLUDES)`, declares `LOCAL_HDRS += common.h`, and builds three `TEST_GEN_PROGS`: `lsm_get_self_attr_test`, `lsm_list_modules_test`, and `lsm_set_self_attr_test`. Each target depends on its test source plus `common.c`.

## Control Flow
The file includes `../lib.mk`, then defines per-target dependencies so the shared helper object participates in all three binaries. `EXTRA_CLEAN` removes `$(OUTPUT)/common.o`.

## Dependencies
The build depends on installed/generated kernel headers that include the LSM UAPI and syscall numbers. The comment explicitly notes that headers should be installed from the kernel tree first.

## Integration Points
This file integrates LSM syscall tests into kselftest and ensures shared helpers are consistently linked. The resulting binaries use `/sys/kernel/security/lsm`, `/proc/self/attr/*`, and `lsm_*` syscalls.

## Risks
Out-of-date kernel headers can cause missing syscall wrappers, constants, or `struct lsm_ctx` mismatches. If `common.o` cleanup is wrong, stale helper builds could mask source changes.

## Test/Build Signals
Successful build creates three generated test binaries. Runtime skips/failures are handled inside the harness tests; build failures usually point to missing headers or unsupported LSM UAPI in the build environment.
