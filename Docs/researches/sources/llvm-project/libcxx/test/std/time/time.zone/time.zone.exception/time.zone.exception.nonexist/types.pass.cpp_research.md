# Research: sources/llvm-project/libcxx/test/std/time/time.zone/time.zone.exception/time.zone.exception.nonexist/types.pass.cpp

## Purpose
Checks type properties and copy/move behavior for `std::chrono::nonexistent_local_time`.

## Important APIs/Data Structures
Uses `std::runtime_error` inheritance checks, construction from `local_seconds` and `local_info`, and copy/move type traits.

## Control Flow
Static assertions validate inheritance, constructibility, destructibility, and assignability. `main` then performs copy construction, copy assignment, move construction, and move assignment.

## Dependencies
Requires C++20 tzdb support with filesystem/localization and compiler warning suppressions for deprecated copy diagnostics. Includes `<chrono>`, `<stdexcept>`, `<type_traits>`, and `<utility>`.

## Integration Points
Ensures nonexistent-time exceptions behave like ordinary runtime errors for user code and tests.

## Risks
Public copy/move traits depend on the exception implementation and base class behavior.

## Test/Build Signals
Passing confirms the exception type is not default constructible but is otherwise copyable/movable and runtime-error compatible.
