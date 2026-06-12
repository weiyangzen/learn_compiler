# Research: sources/llvm-project/libcxx/test/tools/clang_tidy_checks/utilities.hpp

## Purpose
Provides a shared helper for detecting implementation-reserved ugly names.

## Important APIs/Data Structures
is_ugly_name(std::string_view).

## Control Flow
Returns true when a name starts with underscore followed by uppercase ASCII or contains a double underscore.

## Dependencies
Depends on <string_view>.

## Integration Points
Used by nodebug_on_aliases.cpp and uglify_attributes.cpp for consistent libc++ naming-policy checks.

## Risks
The helper encodes a simplified reserved-name policy; changes affect multiple clang-tidy diagnostics.

## Test/Build Signals
Compile-time inclusion and downstream clang-tidy diagnostics are the signals.
