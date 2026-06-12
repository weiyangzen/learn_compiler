# Research: sources/llvm-project/libcxx/test/std/time/time.zone/time.zone.exception/time.zone.exception.ambig/types.pass.cpp

## Purpose
Checks type properties of `std::chrono::ambiguous_local_time`.

## Important APIs/Data Structures
Uses type traits to assert it derives from `std::runtime_error`, is not default-constructible, and supports destruction, copy/move construction, and copy/move assignment.

## Control Flow
Compile-time assertions validate properties. `main` constructs an exception from `local_seconds` and an ambiguous `local_info`, then exercises copy and move construction/assignment.

## Dependencies
Requires C++20 tzdb support with filesystem/localization and suppresses deprecated copy warnings for some compilers. Includes `<chrono>`, `<stdexcept>`, and `<type_traits>`.

## Integration Points
Guards exception object semantics expected by users catching and propagating chrono local-time errors.

## Risks
Assignment properties are sensitive to the implementation's inheritance from `runtime_error` and compiler deprecation diagnostics.

## Test/Build Signals
Passing confirms the public exception type is usable as a normal copyable/movable runtime error.
