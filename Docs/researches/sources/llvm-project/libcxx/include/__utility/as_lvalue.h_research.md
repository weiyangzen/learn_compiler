# Research: sources/llvm-project/libcxx/include/__utility/as_lvalue.h

## Purpose
Defines internal `__as_lvalue`, forcing an rvalue expression to be treated as an lvalue reference in controlled libc++ internals.

## Important APIs/Data Structures
`__as_lvalue(T&&) -> T&` is constexpr and lifetime-bound outside C++03.

## Control Flow
The function returns `static_cast<T&>(t)`, changing value category without moving or copying.

## Dependencies
Uses `__config` and undef-macro plumbing.

## Integration Points
Useful in forwarding-heavy internals that need to re-expose a named object as an lvalue regardless of the original expression category.

## Risks
Misuse can extend access to a temporary beyond its lifetime. The lifetimebound annotation helps diagnostics but cannot make unsafe call sites correct.

## Test/Build Signals
Compile tests should check value category, constexpr use, and absence in C++03 mode.
