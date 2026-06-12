# Research: sources/llvm-project/libcxx/include/__type_traits/reference_converts_from_temporary.h

## Purpose
Exposes C++23 `reference_converts_from_temporary`, detecting conversions that would bind a reference to a temporary object.

## Important APIs/Data Structures
`reference_converts_from_temporary<T, U>` and `_v` derive from/return `__reference_converts_from_temporary(T, U)` under the C++23 gate.

## Control Flow
The trait is a direct compiler-builtin query with no fallback logic in this header.

## Dependencies
Includes `integral_constant.h` and `__config`.

## Integration Points
Supports constructor constraints for library types that accept converting reference arguments and must avoid dangling results.

## Risks
Availability and exact answers are compiler-dependent. Misusing it outside reference-target contexts can produce surprising but standard-conforming results.

## Test/Build Signals
Compile tests should cover converting constructors, safe lvalue bindings, unsafe prvalue bindings, and standard-version visibility.
