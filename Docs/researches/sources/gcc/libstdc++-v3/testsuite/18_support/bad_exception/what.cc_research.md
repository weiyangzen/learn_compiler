# Research: sources/gcc/libstdc++-v3/testsuite/18_support/bad_exception/what.cc

## Purpose
This runtime test checks that `std::bad_exception::what()` returns the expected stable diagnostic string used by libstdc++ for that standard exception type.

## Important APIs/Data Structures
The local API surface is a small `test01()` helper plus `main()`. It relies on the exception type under test, `std::strcmp`, and the testsuite `VERIFY` macro to compare the returned C string against the expected literal.

## Control Flow
Execution constructs the exception object, calls `what()`, compares the result to the expected spelling, and fails through `VERIFY` if the value differs. `main()` simply runs the helper.

## Dependencies
The file depends on the relevant standard exception header, `<cstring>`, and `<testsuite_hooks.h>` for the assertion harness.

## Integration Points
It integrates with the ABI/user-visible diagnostics contract for standard exception objects. A change here would be visible to programs that inspect `what()` text directly.

## Risks
String-based tests are precise but brittle if the implementation intentionally changes wording. They also validate only the default object case, not derived or localized behavior.

## Test/Build Signals
The signal is a runtime pass/fail result driven by `VERIFY` in `main()`.
