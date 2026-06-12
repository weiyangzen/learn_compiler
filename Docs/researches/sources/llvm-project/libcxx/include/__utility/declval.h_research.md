# Research: sources/llvm-project/libcxx/include/__utility/declval.h

## Purpose
Implements `std::declval`, allowing expression type formation for non-constructible types in unevaluated contexts.

## Important APIs/Data Structures
Internal overloads `__declval<T>(int/long)` choose `T&&` or `T`; public `declval<T>() noexcept` returns `decltype(__declval<T>(0))` and contains a static assertion to reject evaluated use.

## Control Flow
In unevaluated contexts, only the function type matters. If a call is ever evaluated, the body static-asserts unconditionally.

## Dependencies
Uses `__config` and `is_same` builtin macro support.

## Integration Points
Foundational for detection idioms, `invoke_result`, constraints, and traits throughout libc++.

## Risks
It must never be odr-used. Diagnostics should clearly explain evaluated misuse. Volatile deprecation suppression keeps old type forms usable.

## Test/Build Signals
Compile tests should verify unevaluated use with incomplete/non-constructible types and expected failure when evaluated.
