# Research: sources/llvm-project/flang/include/flang/Evaluate/constant.h

## Purpose
This header defines the typed constant representation used in evaluated Fortran expressions. Constants can be scalar or array-valued, can carry non-default lower bounds for folding named constants, and have special storage for character and derived-type values.

## Important APIs/data structures
`ConstantSubscripts` is the vector representation for shapes and one-based subscripts. `TotalElementCount`, `ValidateDimensionOrder`, and `HasNegativeExtent` support shape validation.

`ConstantBounds` stores shape and lower bounds, exposes rank/corank, computes ubounds, increments subscripts, and maps subscripts to offsets.

`ConstantBase<RESULT, ELEMENT>` holds a result type and vector of element values for non-character constants. `Constant<T>` adds scalar extraction, element access, reshape, and copy support.

The character specialization stores one contiguous string plus element length and Hollerith marker. The `SomeDerived` specialization stores `StructureConstructorValues`, keyed by component symbols.

## Control flow
Array traversal flows through `ConstantBounds::IncrementSubscripts` and `SubscriptsToOffset`. Reshape and copy operations reuse bounds and optional dimension order. Character constants compute scalar strings from contiguous storage.

## Dependencies
The header depends on `formatting.h`, `type.h`, common references, default kinds, and semantic symbols. It forward-declares `StructureConstructor` and uses `Expr<SomeType>` through copyable indirection.

## Integration points
`expression.h` embeds `Constant<T>` as a core expression alternative. `fold.h` unwraps constants for scalar folding. `shape.h` converts `ConstantSubscripts` and constant shape arrays. DATA initialization and static image code consume constant values.

## Risks
Non-default lower bounds are intentionally representable even though Fortran literal constants cannot express them; callers must avoid leaking this internal representation into source-level formatting incorrectly. Character byte lengths depend on kind and must match initialization sizes. Derived constants depend on stable component symbol comparison.

## Test/build signals
Template instantiation macros cover intrinsic kinds and derived constants. Tests should exercise scalar vs array constants, lower-bound preservation, `RESHAPE` ordering, character substrings and padding, derived component maps, and negative or overflowing extents.
