# Research: sources/linux/tools/testing/selftests/arm64/signal/test_signals_utils.c

## Purpose

`sources/linux/tools/testing/selftests/arm64/signal/test_signals_utils.c` implements the arm64 signal test harness: signal dispatch, live ucontext capture, feature probing, timeout handling, and testcase execution.

## Important APIs and Data Structures

Important APIs, data structures, and macros include:
- `unblock_signal`
- `default_result`
- `handle_signal_unsupported`
- `handle_signal_trigger`
- `handle_signal_ok`
- `handle_signal_copyctx`
- `default_handler`
- `default_setup`
- `default_trigger`
- `test_init`
- `test_setup`
- `test_run`

## Control Flow

The harness discovers `struct tdescr` test descriptors, prepares feature and signal state, captures a live `ucontext_t` through a signal handler when needed, dispatches run/trigger callbacks, and converts pass/fail/skip decisions into kselftest output.

## Dependencies

It depends on the local signal harness headers, testcase headers, kselftest, and arm64 signal-context UAPI definitions; direct includes are <stdio.h>, <stdlib.h>, <signal.h>, <string.h>, <unistd.h>, <assert.h>, <sys/auxv.h>, <linux/auxvec.h>, <ucontext.h>, <asm/unistd.h>, <kselftest.h>, "test_signals.h", "test_signals_utils.h", "testcases/testcases.h".

## Integration Points

It integrates with all `signal/testcases/*` files through the shared descriptor ABI, with `signals.S` for fake sigreturn, and with the signal Makefile for testcase discovery and linking.

## Risks

Risks include ABI drift in signal-frame records, architecture-feature probing errors, unexpected signal nesting, bad timeout behavior, and tests that rely on exact PC advancement after trapping instructions.

## Test and Build Signals

Build signals are successful generation/linking of signal testcase binaries. Runtime signals are per-test kselftest output, expected signal delivery, timeout handling, and context validation messages.
