# Research: sources/llvm-project/libcxx/test/libcxx/assertions/modes/extensive.pass.cpp

## Purpose
This test verifies that libc++ assertions trigger by default when extensive hardening mode is enabled.

## Important APIs/Data Structures
It uses `<cassert>` and `check_assertion.h` to run a failing assertion through the libc++ assertion harness.

## Control Flow
`main` executes a checked assertion scenario and expects the harness to observe a failure. Normal completion of the failing condition would indicate extensive hardening was not active.

## Dependencies
Lit requires `libcpp-hardening-mode=extensive`, Unix headers, and C++11 or later.

## Integration Points
It validates the default assertion behavior for extensive hardening mode, which should enforce a broad set of library preconditions.

## Risks
Hardening-mode macro drift or assertion semantic changes can make extensive mode behave like unchecked/observe mode.

## Test/Build Signals
Passing confirms extensive hardening emits enforceable assertions in the tested configuration.
