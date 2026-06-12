# Research: sources/linux/tools/testing/selftests/syscall_user_dispatch/sud_test.c

## Purpose
`sud_test.c` is the correctness test suite for the `PR_SET_SYSCALL_USER_DISPATCH` prctl API. It validates dispatch triggering, invalid prctl arguments, SIGSYS metadata, selector behavior, disabling dispatch, and inclusive/exclusive dispatch ranges.

## Important APIs/Data Structures
The file uses `kselftest_harness.h` macros `TEST`, `TEST_SIGNAL`, `ASSERT_EQ`, and `EXPECT_EQ`. It defines fallback prctl constants, selector macros `SYSCALL_DISPATCH_ON/OFF`, `MAGIC_SYSCALL_1`, global selector `glob_sel`, counters and captured `SIGSYS` fields, and `syscall_addr` captured from `siginfo_t.si_call_addr`.

## Control Flow
Signal-trigger tests enable dispatch and block the selector, then expect `sysinfo()` or a bad selector to raise `SIGSYS`. `bad_prctl_param` calls helper wrappers to verify accepted and rejected prctl argument combinations. `dispatch_and_return` installs `handle_sigsys()`, verifies the invalid syscall normally fails when dispatch is off, then blocks dispatch and expects the handler to emulate return. `disable_dispatch` enables then disables dispatch and checks later selector changes do not intercept `sysinfo()`. `direct_dispatch_range` allows the whole address space. `dispatch_range` uses `test_range()` to compare exclusive and inclusive address ranges around the captured syscall address.

## Dependencies
It depends on `sys/prctl.h`, signal handling, syscall ABI details, `asm/unistd.h`, `sysinfo`, and kernel support for `CONFIG_SYSCALL_USER_DISPATCH`. RISC-V-specific ucontext adjustment is present for syscall return emulation.

## Integration Points
The Makefile builds this as the primary `TEST_GEN_PROGS` binary. It is run by kselftest and reports through the harness.

## Risks
Tests rely on architecture-specific assumptions about syscall return registers and signal context. `ASSERT_EQ(0, prctl(...))` messages treat failure as unsupported, but failures could also be ABI regressions. Address-range tests depend on the signal handler first capturing a meaningful `si_call_addr`.

## Test/Build Signals
Pass means all harness tests complete without unexpected SIGSYS, errno, selector, or range failures. Unsupported kernels fail the enabling assertions with diagnostic logs rather than silently skipping in this file.
