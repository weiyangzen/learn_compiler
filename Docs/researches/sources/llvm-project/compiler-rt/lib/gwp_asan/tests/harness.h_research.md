# Research: sources/llvm-project/compiler-rt/lib/gwp_asan/tests/harness.h

## Purpose
This header provides the shared test framework adaptation, allocator fixtures, output capture support, and helper declarations for GWP-ASan unit tests.

## Important APIs/Data Structures
Defines gtest/zxtest compatibility, `gwp_asan::test::getPrintfFunction`, helper declarations, `DefaultGuardedPoolAllocator`, `CustomGuardedPoolAllocator`, `BacktraceGuardedPoolAllocator`, and death-test aliases.

## Control Flow
Fixtures initialize `GuardedPoolAllocator` in `SetUp` and call `uninitTestOnly` in `TearDown`. The backtrace fixture configures sanitizer-common backtrace, installs optional signal handlers, and captures report output into a static string in recoverable mode.

## Dependencies
Depends on gtest or zxtest, allocator/options headers, optional backtrace/printf/signal-handler APIs, and varargs support.

## Integration Points
Every GWP-ASan unit test in this subset includes the harness. It wires tests to allocator lifecycle and optional crash-report components.

## Risks
Static output capture is shared by parameterized tests and must be cleared during setup. Fixture teardown order matters because signal handlers reference the allocator.

## Test/Build Signals
A failure in fixture setup usually cascades across many tests. Successful use indicates allocator initialization, optional backtrace, and signal-handler installation are compatible.
