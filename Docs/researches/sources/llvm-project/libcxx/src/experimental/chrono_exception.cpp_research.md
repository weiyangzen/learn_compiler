# Research: sources/llvm-project/libcxx/src/experimental/chrono_exception.cpp

## Purpose
Defines diagnostics for chrono time-zone related exception types.

## Important APIs/Data Structures
Exports `ambiguous_local_time::what()` and `nonexistent_local_time::what()` style chrono exception behavior under TZDB availability.

## Control Flow
The source supplies small out-of-line `what()` definitions in the chrono exception hierarchy.

## Dependencies
Depends on `<chrono>`, ABI annotations, and `_LIBCPP_AVAILABILITY_TZDB`. Direct includes observed in the file include `chrono`. Notable gates/macros include `_LIBCPP_AVAILABILITY_TZDB`, `_LIBCPP_BEGIN_EXPLICIT_ABI_ANNOTATIONS`, `_LIBCPP_BEGIN_NAMESPACE_STD`, `_LIBCPP_END_EXPLICIT_ABI_ANNOTATIONS`, `_LIBCPP_END_NAMESPACE_STD`, `_LIBCPP_EXPORTED_FROM_ABI`.

## Integration Points
Used by time-zone conversion APIs when local times are ambiguous or nonexistent.

## Risks
Availability macros and diagnostic strings must match headers/tests; TZDB-disabled builds must not require these symbols.

## Test/Build Signals
chrono/tzdb exception tests and symbol availability checks validate it.
