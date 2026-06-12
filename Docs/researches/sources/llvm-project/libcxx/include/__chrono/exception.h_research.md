# Research: sources/llvm-project/libcxx/include/__chrono/exception.h

## Purpose

Defines C++20 timezone exceptions for nonexistent and ambiguous local times when experimental TZDB support is enabled.

## Important APIs and Data Structures

Provides `chrono::nonexistent_local_time`, `chrono::ambiguous_local_time`, and helpers `__throw_nonexistent_local_time` and `__throw_ambiguous_local_time`. Exception messages are formatted from `local_time` and `local_info` transition data.

## Control Flow

Constructors assert the supplied `local_info::result` matches the exception kind, create a detailed `runtime_error` message, and exported destructors act as key functions. Throw helpers either throw or verbose-abort under no-exceptions builds.

## Dependencies

Depends on calendar/local_info/time_point, availability macros, verbose abort, `<format>`, `<stdexcept>`, and `<string>`, gated by experimental TZDB and C++20.

## Integration Points

Used by timezone conversion APIs when resolving local times through gaps or ambiguous transitions.

## Risks

Message formatting is user-visible and standard-specified. Exception availability, no-exceptions behavior, and precondition assertions must line up with timezone database behavior.

## Test/Build Signals

Tests should cover both exception types, formatted messages, throw helpers with and without exceptions, local_info precondition assertions, and TZDB build gates. These headers are gated heavily by `_LIBCPP_STD_VER`, localization, filesystem, and experimental TZDB macros, so build-matrix coverage matters.
