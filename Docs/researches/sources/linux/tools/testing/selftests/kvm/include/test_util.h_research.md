# Research: sources/linux/tools/testing/selftests/kvm/include/test_util.h

## Purpose
Provides common selftest utilities for assertions, logging, parsing, timing, random guest data, memory backing selection, alignment, and string/clock helpers.

## Important APIs/data structures
`TEST_REQUIRE`, `TEST_ASSERT`, `TEST_ASSERT_EQ`, `TEST_ASSERT_KVM_EXIT_REASON`, `TEST_FAIL`, `TEST_EXPECT_SIGBUS`, time helpers, `struct guest_random_state`, `enum vm_mem_backing_src_type`, backing-source helpers, `align_up()`, `align_down()`, `atoi_*()`, guest snprintf, and clocksource helpers.

## Control flow
Tests use assert/require macros for fail/skip control, parse command-line sizes and backing modes, and call timing/random helpers in host or guest code.

## Dependencies
Standard C/POSIX headers, `kselftest.h`, Linux types, mmap/fcntl/signal APIs.

## Integration points
Included by `kvm_util.h`, syscall wrappers, memory utilities, and many tests.

## Risks
Assertion macros exit the test process; misuse in guest code must be routed through ucall assertions. Backing-source assumptions depend on host hugepage and THP configuration.

## Test/build signals
Failing assertions include file/line and expression; skip paths use kselftest output.
