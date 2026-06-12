# Research: sources/llvm-project/compiler-rt/lib/sanitizer_common/tests/sanitizer_type_traits_test.cpp

## Purpose
This unit test verifies sanitizer's lightweight type-traits utilities used where standard library dependencies are constrained.

## Important APIs/Data Structures
It exercises `is_same`, `conditional`, `remove_reference`, `move`, `forward`, `is_trivially_destructible`, and `is_trivially_copyable`. `TestStruct` provides a non-trivial comparison point.

## Control Flow
Tests use compile-time trait values and runtime forwarding/move expressions to verify type selection, reference removal, const forwarding, and triviality detection for scalar, struct, and STL vector-related types.

## Dependencies
The file depends on `sanitizer_type_traits.h`, sanitizer internal definitions, GoogleTest, and `<vector>`.

## Integration Points
These traits support sanitizer containers and allocator templates without relying heavily on libc++.

## Risks
Trait behavior must match the subset of standard semantics expected by sanitizer code. Compiler builtin differences can affect triviality results.

## Test/Build Signals
Passing indicates sanitizer type traits preserve expected compile-time and forwarding semantics for the covered types.
