# Research: sources/linux/tools/testing/selftests/arm64/signal/signals.S

## Purpose

`sources/linux/tools/testing/selftests/arm64/signal/signals.S` contains assembly entry points used by arm64 signal selftests to invoke fake sigreturn frames and low-level signal-return paths.

## Important APIs and Data Structures

Important APIs, data structures, and macros include:
- `the signal harness symbols in this file`

## Control Flow

The harness discovers `struct tdescr` test descriptors, prepares feature and signal state, captures a live `ucontext_t` through a signal handler when needed, dispatches run/trigger callbacks, and converts pass/fail/skip decisions into kselftest output.

## Dependencies

It depends on the local signal harness headers, testcase headers, kselftest, and arm64 signal-context UAPI definitions; direct includes are <asm/unistd.h>.

## Integration Points

It integrates with all `signal/testcases/*` files through the shared descriptor ABI, with `signals.S` for fake sigreturn, and with the signal Makefile for testcase discovery and linking.

## Risks

Risks include ABI drift in signal-frame records, architecture-feature probing errors, unexpected signal nesting, bad timeout behavior, and tests that rely on exact PC advancement after trapping instructions.

## Test and Build Signals

Build signals are successful generation/linking of signal testcase binaries. Runtime signals are per-test kselftest output, expected signal delivery, timeout handling, and context validation messages.
