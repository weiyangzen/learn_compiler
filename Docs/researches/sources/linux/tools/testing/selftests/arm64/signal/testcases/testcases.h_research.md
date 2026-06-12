# Research: sources/linux/tools/testing/selftests/arm64/signal/testcases/testcases.h

## Purpose

`sources/linux/tools/testing/selftests/arm64/signal/testcases/testcases.h` defines signal-frame test helpers, fake sigframe layout, reserved-record navigation macros, context flags, and validation entry points.

## Important APIs and Data Structures

Important APIs, data structures, and macros include:
- `validate_reserved`
- `write_terminator_record`
- `fake_sigframe`
- `_aarch64_ctx`
- `__TESTCASES_H__`
- `FPSIMD_CTX`
- `SVE_CTX`
- `ZA_CTX`
- `EXTRA_CTX`
- `ZT_CTX`
- `FPMR_CTX`
- `GCS_CTX`

## Control Flow

The harness discovers `struct tdescr` test descriptors, prepares feature and signal state, captures a live `ucontext_t` through a signal handler when needed, dispatches run/trigger callbacks, and converts pass/fail/skip decisions into kselftest output.

## Dependencies

It depends on the local signal harness headers, testcase headers, kselftest, and arm64 signal-context UAPI definitions; direct includes are <stddef.h>, <stdio.h>, <stdbool.h>, <stdint.h>, <stdlib.h>, <ucontext.h>, <signal.h>, <asm/sigcontext.h>.

## Integration Points

It integrates with all `signal/testcases/*` files through the shared descriptor ABI, with `signals.S` for fake sigreturn, and with the signal Makefile for testcase discovery and linking.

## Risks

Risks include ABI drift in signal-frame records, architecture-feature probing errors, unexpected signal nesting, bad timeout behavior, and tests that rely on exact PC advancement after trapping instructions.

## Test and Build Signals

Build signals are successful generation/linking of signal testcase binaries. Runtime signals are per-test kselftest output, expected signal delivery, timeout handling, and context validation messages.
