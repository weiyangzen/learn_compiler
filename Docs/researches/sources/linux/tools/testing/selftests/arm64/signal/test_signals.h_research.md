# Research: sources/linux/tools/testing/selftests/arm64/signal/test_signals.h

## Purpose

`sources/linux/tools/testing/selftests/arm64/signal/test_signals.h` defines the signal test descriptor contract, feature bits, runtime flags, and extern hooks shared by the runner, utilities, and testcases.

## Important APIs and Data Structures

Important APIs, data structures, and macros include:
- `tdescr`
- `__TEST_SIGNALS_H__`
- `__stringify_1`
- `__stringify`
- `get_regval`
- `FEAT_SSBS`
- `FEAT_SVE`
- `FEAT_SME`
- `FEAT_SME_FA64`
- `FEAT_SME2`
- `FEAT_GCS`

## Control Flow

The harness discovers `struct tdescr` test descriptors, prepares feature and signal state, captures a live `ucontext_t` through a signal handler when needed, dispatches run/trigger callbacks, and converts pass/fail/skip decisions into kselftest output.

## Dependencies

It depends on the local signal harness headers, testcase headers, kselftest, and arm64 signal-context UAPI definitions; direct includes are <signal.h>, <stdbool.h>, <ucontext.h>, <asm/ptrace.h>, <asm/hwcap.h>.

## Integration Points

It integrates with all `signal/testcases/*` files through the shared descriptor ABI, with `signals.S` for fake sigreturn, and with the signal Makefile for testcase discovery and linking.

## Risks

Risks include ABI drift in signal-frame records, architecture-feature probing errors, unexpected signal nesting, bad timeout behavior, and tests that rely on exact PC advancement after trapping instructions.

## Test and Build Signals

Build signals are successful generation/linking of signal testcase binaries. Runtime signals are per-test kselftest output, expected signal delivery, timeout handling, and context validation messages.
