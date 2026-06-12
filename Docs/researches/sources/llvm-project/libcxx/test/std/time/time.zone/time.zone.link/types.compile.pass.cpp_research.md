# Research: sources/llvm-project/libcxx/test/std/time/time.zone/time.zone.link/types.compile.pass.cpp

## Purpose
Compile-time checks for `std::chrono::time_zone_link` copy/move traits.

## Important APIs/Data Structures
Uses concepts and type traits to assert libc++ does not expose copy construction/assignment but does support move construction and move assignment.

## Control Flow
The file contains only `static_assert` and `LIBCPP_STATIC_ASSERT` checks; no runtime code is needed.

## Dependencies
Requires C++20 tzdb support with filesystem/localization. Includes `<chrono>`, `<concepts>`, `<type_traits>`, and `test_macros.h`.

## Integration Points
Documents the object-semantics surface of link entries stored in `tzdb.links`.

## Risks
The non-copyable checks are libc++ specific. The comment notes runtime move testing is impractical because users cannot obtain non-const references to real link entries.

## Test/Build Signals
Passing compilation confirms the expected copy/move type traits for the public class.
