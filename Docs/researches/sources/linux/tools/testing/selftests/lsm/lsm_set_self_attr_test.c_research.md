# Research: sources/linux/tools/testing/selftests/lsm/lsm_set_self_attr_test.c

## Purpose
This file tests negative and validation paths for `lsm_set_self_attr()`. It focuses on rejected null contexts, undersized payloads, invalid flags, and unsupported combined attributes.

## Important APIs/Data Structures
The tests use `struct lsm_ctx`, `LSM_ATTR_CURRENT`, `LSM_ATTR_PREV`, and the shared syscall wrappers from `common.h`. When label-capable LSMs are present, the test first fills a context using `lsm_get_self_attr()` to make the set call use realistic data.

## Control Flow
Each `TEST()` allocates or prepares minimal input, optionally populates current attributes, invokes `lsm_set_self_attr()` with intentionally invalid parameters, and asserts a `-1` return. Unlike the get/list tests, it does not check exact errno values.

## Dependencies
It depends on LSM get/set syscalls, the kselftest harness, page-sized allocation, and the shared `attr_lsm_count()` helper.

## Integration Points
The file complements the get/list tests by covering write-side syscall validation without trying to alter security state successfully. It links `common.c` through the LSM Makefile.

## Risks
Because it does not assert specific errno values, it catches acceptance regressions but not all error-code ABI changes. It only tests invalid set paths and provides no positive coverage for changing attributes under a specific LSM policy.

## Test/Build Signals
Harness pass means all invalid set attempts failed as expected. Any successful `lsm_set_self_attr()` call in these cases is a test failure and likely indicates validation regression.
