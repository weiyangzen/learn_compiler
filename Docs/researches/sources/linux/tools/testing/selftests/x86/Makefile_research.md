# Research: sources/linux/tools/testing/selftests/x86/Makefile

## Purpose
This Makefile defines the x86 selftest build matrix for 32-bit and 64-bit binaries, selects targets based on compiler capability, and adds special compiler/linker inputs for tests that need assembly helpers or xstate support.

## Important APIs/Data Structures
Important variables include `CAN_BUILD_I386`, `CAN_BUILD_X86_64`, `CAN_BUILD_WITH_NOPIE`, target lists such as `TARGETS_C_BOTHBITS`, `TARGETS_C_32BIT_ONLY`, `TARGETS_C_64BIT_ONLY`, and generated `BINARIES_32/64`. The `extra-files` macro attaches extra source dependencies per target.

## Control Flow
The Makefile probes compiler support with `check_cc.sh`, populates 32-bit and 64-bit target lists, registers built binaries as `TEST_PROGS`, and emits pattern rules that compile each test with `-m32` or `-m64`. It warns when a 64-bit host cannot build 32-bit tests.

## Dependencies
It depends on `../lib.mk`, compiler multilib support, `helpers.h`, test C files, selected assembly helpers, and `xstate.c` for AMX/AVX/APX tests.

## Integration Points
This file is the central build registration point for the x86 selftests. It also encodes special cases for static entry-state testing, non-executable stack testing, clang-compatible helper inputs, and no-PIE linking.

## Risks
Coverage depends heavily on compiler and libc multilib availability. The Makefile intentionally avoids passing headers as compiler inputs for clang compatibility, so dependency and link inputs must stay separated.

## Test/Build Signals
`check_cc.sh` results determine built targets. Build warnings about missing 32-bit support are expected signals, while per-target compile failures often indicate missing architecture flags, helper assembly, or headers.
