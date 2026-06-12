# Research: sources/llvm-project/clang-tools-extra/clang-tidy/cppcoreguidelines/NoMallocCheck.cpp

## Purpose
Implements C++ Core Guidelines warnings for manual C-style allocation, reallocation, and deallocation calls.

## Important APIs/data structures
Uses options `Allocations`, `Reallocations`, and `Deallocations`; matcher bindings `allocation`, `realloc`, and `free`; and category-specific recommendation text.

## Control flow
`registerMatchers()` parses configured function-name lists and binds calls to each category. `check()` determines which binding matched and emits a diagnostic suggesting containers/smart pointers, `std::vector`/`std::string`, or RAII.

## Dependencies
Uses AST matchers, tidy option string-list parsing, and source ranges.

## Integration points
Registered as `cppcoreguidelines-no-malloc` in the listed module.

## Risks
Only direct function names are matched; wrappers, aliases, placement APIs, or custom allocators require configuration or are missed.

## Test/build signals
Tests should cover defaults, custom function lists, each diagnostic recommendation, C++ language gating, and non-matching functions.
