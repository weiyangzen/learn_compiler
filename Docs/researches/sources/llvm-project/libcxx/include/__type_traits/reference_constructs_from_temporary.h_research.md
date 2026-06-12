# Research: sources/llvm-project/libcxx/include/__type_traits/reference_constructs_from_temporary.h

## Purpose
Exposes C++23 lifetime-safety trait `reference_constructs_from_temporary` and an internal variable for detecting dangling reference construction.

## Important APIs/Data Structures
Public `reference_constructs_from_temporary<T, U>` and `_v` wrap `__reference_constructs_from_temporary`; internal `__reference_constructs_from_temporary_v<T, U>` is always provided.

## Control Flow
Instantiation delegates directly to the compiler builtin for the two type operands.

## Dependencies
Includes `integral_constant.h` and `__config`.

## Integration Points
Used by tuple, pair, optional, variant, and other constructors that must reject binding references to temporaries.

## Risks
Trait correctness depends on frontend lifetime analysis. It is feature-sensitive and should not be approximated with `is_constructible` alone.

## Test/Build Signals
Compile-only tests should exercise reference members, direct construction from prvalues, lvalue-safe cases, and C++23 public API gates.
