# Research: sources/linux/tools/testing/selftests/arm64/signal/test_signals_utils.h

## Purpose

`sources/linux/tools/testing/selftests/arm64/signal/test_signals_utils.h` declares signal-harness utility functions and macros used by the runner and testcases.

## Important APIs and Data Structures

Important APIs, data structures, and macros include:
- `test_init`
- `test_setup`
- `test_cleanup`
- `test_run`
- `test_result`
- `feats_ok`
- `fake_sigreturn`
- `__TEST_SIGNALS_UTILS_H__`
- `__NR_prctl`
- `gcs_set_state`

## Control Flow

The harness discovers `struct tdescr` test descriptors, prepares feature and signal state, captures a live `ucontext_t` through a signal handler when needed, dispatches run/trigger callbacks, and converts pass/fail/skip decisions into kselftest output.

## Dependencies

It depends on the local signal harness headers, testcase headers, kselftest, and arm64 signal-context UAPI definitions; direct includes are <assert.h>, <stdio.h>, <stdint.h>, <string.h>, <linux/compiler.h>, "test_signals.h".

## Integration Points

It integrates with all `signal/testcases/*` files through the shared descriptor ABI, with `signals.S` for fake sigreturn, and with the signal Makefile for testcase discovery and linking.

## Risks

Risks include ABI drift in signal-frame records, architecture-feature probing errors, unexpected signal nesting, bad timeout behavior, and tests that rely on exact PC advancement after trapping instructions.

## Test and Build Signals

Build signals are successful generation/linking of signal testcase binaries. Runtime signals are per-test kselftest output, expected signal delivery, timeout handling, and context validation messages.
