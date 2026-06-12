# Research: sources/linux/tools/testing/selftests/sync/synctest.h

## Purpose
`synctest.h` provides the sync selftest-specific assertion macro, test runner macro, and function declarations for all individual sync test cases.

## Important APIs/Data Structures
`ASSERT(cond, msg)` prints a kselftest error message and returns `1` from the current test function on failure. `RUN_TEST(x)` expands to `run_test((x), #x)`. The header declares allocation, one-timeline fence, merge, multi-timeline wait, and three stress test functions.

## Control Flow
There is no independent runtime flow. The macros shape control flow in every test file: failed assertions short-circuit the current test with nonzero status, and `RUN_TEST()` routes each function through the forked runner in `sync_test.c`.

## Dependencies
It includes `stdio.h` and `../kselftest.h`. It assumes `run_test()` is visible in the including translation unit; in practice `sync_test.c` includes this header after defining a compatible static function.

## Integration Points
All sync test files include this header for assertions and declarations. It is the shared contract between individual test implementations and the central runner.

## Risks
Because `ASSERT()` uses `return 1`, it only works in functions returning integer-like status and can bypass cleanup blocks after the assertion point. The macro prints the provided message exactly, so messages must include any desired newline.

## Test/Build Signals
Compile failures here indicate mismatched test signatures or missing kselftest headers. Runtime behavior is visible through `[ERROR]` messages and per-test failure results from `sync_test.c`.
