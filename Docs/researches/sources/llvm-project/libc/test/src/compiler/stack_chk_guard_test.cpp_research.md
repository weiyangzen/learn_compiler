# Research: sources/llvm-project/libc/test/src/compiler/stack_chk_guard_test.cpp

## Purpose
Tests that calling libc `__stack_chk_fail` terminates with `SIGABRT`.

## Important APIs/Data Structures
Uses `__stack_chk_fail`, `EXPECT_DEATH`, and `WITH_SIGNAL(SIGABRT)`.

## Control Flow
The single death test invokes `__stack_chk_fail()` in a child context and expects abort signaling.

## Dependencies
Includes signal macros, `src/compiler/__stack_chk_fail.h`, and the unit-test framework.

## Integration Points
Validates the compiler-runtime failure hook used when stack protector checks detect corruption.

## Risks
Coverage is limited to direct invocation; it does not synthesize actual stack canary corruption. Death-test behavior may vary under sanitizers or custom signal handling.

## Test/Build Signals
Passing signal is child termination by `SIGABRT`.
