# Research: sources/llvm-project/libcxx/include/__mutex/tag_types.h

## Purpose

Defines standard mutex lock tag types and constants used to select deferred, try, and adopt-lock constructors.

## Important APIs/data structures

Provides `defer_lock_t`, `try_to_lock_t`, `adopt_lock_t`, and the constants `defer_lock`, `try_to_lock`, and `adopt_lock`. Constants are inline constexpr in C++17 and later, and extern/constexpr declarations in older modes depending on ABI configuration.

## Control flow

The types are empty explicit-constructor tags with no runtime behavior. Constructors in `unique_lock`, `lock_guard`, and related locking utilities pattern-match on these types to choose locking policy.

## Dependencies

Depends on libc++ configuration and ABI macros for variable definitions across language modes.

## Integration points

Used by `lock_guard`, `unique_lock`, `scoped_lock`, and lock algorithms to make constructor intent explicit at the call site.

## Risks

Tag object linkage is ABI-sensitive in pre-inline-variable modes. Making constructors non-explicit or changing object definitions could introduce ambiguous overloads or ODR problems.

## Test/build signals

Build signals include overload-selection tests, CTAD-adjacent mutex tests, and ABI/link tests in pre-C++17 and C++17 modes.
