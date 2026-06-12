# Research: sources/libunwind/tests/Ltest-cxx-exceptions.cxx

## Purpose
Checks that linking against local-only libunwind does not break ordinary C++ exception unwinding and destructor execution.

## Important APIs/Data Structures
C++ `try`/`catch`, object lifetime via `Test::counter_`; it includes `<libunwind.h>` but does not call the unwind C API directly.

## Control Flow
Constructs `Test` objects across nested throws and catches. The outer catch verifies that every destructor ran and that the thrown type is preserved, which makes the file an integration test for the exception runtime rather than a cursor API test.

## Dependencies
Depends on the C++ runtime and the local-only libunwind link target.

## Integration Points
Built as `Ltest-cxx-exceptions` and linked against `$(LIBUNWIND_local)` in `tests/Makefile.am` when `SUPPORT_CXX_EXCEPTIONS` is enabled.

## Risks
Because it does not use the public libunwind APIs, failures here are likely ABI/linkage or personality-routine integration issues, which can be subtle to debug.

## Test/Build Signals
Conditional check target in `Makefile.am`.
