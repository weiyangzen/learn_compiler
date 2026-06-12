# Research: sources/gcc/libstdc++-v3/testsuite/17_intro/no_library_allocation.cc

## Purpose
This runtime test checks that startup and the exercised support code do not perform unexpected library allocations before `main()` under the replacement-operator harness.

## Important APIs/Data Structures
The file uses `__gnu_test::counter::count()` from `<replacement_memory_operators.h>` and the `VERIFY` macro from `<testsuite_hooks.h>`. `main()` is the only local function.

## Control Flow
Execution reaches `main()`, queries the allocation counter, and verifies it is still zero. A nonzero count would indicate hidden dynamic allocation before the test body.

## Dependencies
Dependencies are the testsuite allocation-replacement harness and assertion macros.

## Integration Points
It integrates with low-level runtime support expectations around startup allocation behavior and can catch regressions that introduce unintended heap use.

## Risks
This is environment-sensitive because allocator interception and startup paths differ by target and link mode. It also only checks the count at one observation point.

## Test/Build Signals
Runtime pass/fail via `VERIFY` in `main()`.
