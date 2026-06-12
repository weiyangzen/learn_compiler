# Research: sources/llvm-project/libcxx/test/support/copy_move_types.h

## Purpose
Provides finely controlled copy, move, conversion, and assignment probe types for tuple and allocator-aware construction tests.

## Important APIs/data structures
`MutableCopy`, `ConstCopy`, `MutableMove`, and `ConstMove` accept only specific cv/ref copy or move forms and specialize `std::uses_allocator` for `test_allocator<int>`. `ConvertibleFrom<T>` and `ExplicitConstructibleFrom<T>` model implicit and explicit construction from matching reference categories. `TracedCopyMove` counts non-const copy, const copy, non-const move, and const move construction. Tuple-reference probes derive from it. `ImplicitlyConstructible` is a concept for brace conversion. Assignment probes include `CopyAssign`, `ConstCopyAssign`, `MoveAssign`, `ConstMoveAssign`, `AssignableFrom<T>`, and `TracedAssignment`.

## Control flow
Constructors copy stored values and set `alloc_constructed` when invoked through allocator-argument constructors. Traced types increment only the counter corresponding to the selected overload, allowing tests to distinguish fallback paths.

## Dependencies
Uses `test_allocator.h`, `<type_traits>`, and `<tuple>`. Some declarations use C++20 concepts and `requires`.

## Integration points
Used by tuple, pair, optional, variant, and allocator-aware construction tests to verify overload selection, explicitness, allocator propagation, and assignment category.

## Risks
Because several overloads are deleted, small changes in a tested library constructor can turn substitution into hard compilation errors. Tests must inspect the intended counter rather than assume all construction paths are viable.

## Test/build signals
Compile-time concept and overload checks validate viability and explicitness. Runtime or constexpr checks inspect `alloc_constructed` and trace counters.
