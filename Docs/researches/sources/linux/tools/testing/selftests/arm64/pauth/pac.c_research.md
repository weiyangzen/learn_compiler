# Research: sources/linux/tools/testing/selftests/arm64/pauth/pac.c

## Purpose

`sources/linux/tools/testing/selftests/arm64/pauth/pac.c` drives pointer-authentication selftests for PAC key behavior across signing instructions, exec boundaries, key changes, and signal handling.

## Important APIs and Data Structures

Important APIs, data structures, and macros include:
- `sign_specific`
- `sign_all`
- `n_same`
- `n_same_single_set`
- `exec_sign_all`
- `pac_signal_handler`
- `_GNU_SOURCE`
- `PAC_COLLISION_ATTEMPTS`
- `PAC_MASK`
- `ARBITRARY_VALUE`
- `ASSERT_PAUTH_ENABLED`
- `ASSERT_GENERIC_PAUTH_ENABLED`

## Control Flow

The PAC tests sign controlled values, compare signatures across keys and processes, use shared mappings for exec-boundary checks, and deliberately corrupt authenticated control flow where the testcase expects a signal.

## Dependencies

It depends on local `helper.h`, kselftest support, arm64 PAC instructions or compiler builtins, and includes <sys/auxv.h>, <sys/types.h>, <sys/wait.h>, <signal.h>, <setjmp.h>, <sched.h>, "kselftest_harness.h", "helper.h".

## Integration Points

It integrates through the pauth Makefile, which builds the main `pac` test, helper object, assembly corruptor, and the `exec_target` child program.

## Risks

Risks include running on hardware without the required PAC feature, compiler or assembler support for PAC instructions, signal-code differences for corrupt return addresses, and shared-memory layout mismatches between parent and exec target.

## Test and Build Signals

Signals are kselftest pass/skip/fail results from `pac`, successful `exec_target` execution, changed or preserved PAC signatures as expected, and the expected fault path for corrupted PAC state.
