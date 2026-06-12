# Research: sources/llvm-project/flang/lib/Evaluate/fold.cpp

## Purpose

This file supplies the non-template structural folding operations that support the broader folding framework. It folds type-and-shape metadata, subscripts, designator components, structure constructors, array/coarray/data references, substrings, complex parts, implied-do indices, and `TRANSFER()`.

## Important APIs/Data Structures

- `Fold(FoldingContext &, characteristics::TypeAndShape &&)` rewrites type-and-shape metadata.
- `GetConstantSubscript()` folds scalar and triplet subscripts into constant subscript arrays for constant array references.
- `FoldOperation(StructureConstructor &&)` folds derived type constructors and converts them to `Constant<SomeDerived>` when all components are constant-compatible.
- `FoldOperation()` overloads for `Component`, `NamedEntity`, `Triplet`, `Subscript`, `ArrayRef`, `CoarrayRef`, `DataRef`, `Substring`, and `ComplexPart` recursively fold structural expression pieces.
- `GetInt64ArgOr()` returns a folded integer argument or a default.
- `FoldOperation(ImpliedDoIndex &&)` substitutes active implied-do values from the folding context.
- `FoldTransfer()` implements constant folding for Fortran `TRANSFER`.

## Control Flow

Structural folding walks expression components and rewrites nested expressions with `Fold()` or `FoldOperation()` as appropriate. Array subscripts are folded recursively; triplets fill missing lower and upper bounds from the base entity and produce a vector of subscript values when lower, upper, and stride are constant. Structure constructors fold each component under a PDT instance context, check pointer/allocatable constant rules, expand scalar constants to array component shapes when allowed, adjust lower bounds, and package a derived constant only when all component values qualify.

`FoldTransfer()` characterizes the source and mold, computes source byte size, mold type/length, and result extents from optional `SIZE=`, then materializes an `InitialImage` for constant sources when the transfer is reasonably bounded. It also supports a BOZ literal transfer extension by warning and converting to the mold type.

## Dependencies

This file includes public `fold.h`, `fold-implementation.h`, `characteristics.h`, `initial-image.h`, and `tools.h`. It depends on shape and bounds helpers, `InitialImage`, semantic symbol predicates for pointers/allocatables/procedures, PDT context management in `FoldingContext`, diagnostics, and the shared constant/type expression model.

## Integration Points

`fold-implementation.h` declares the structural `FoldOperation()` overloads implemented here and calls them from generic designator and function folding paths. `Folder<T>::ApplySubscripts()` depends on `GetConstantSubscript()` to fold constant array references. `Folder<T>::TRANSFER()` delegates to `FoldTransfer()`. Array constructor implied-do folding in the header uses the same folding context implied-do stack that `FoldOperation(ImpliedDoIndex &&)` reads.

## Risks

Structure constructor folding has many semantic edge cases: null pointers, initial procedure/data targets, allocatable components, scalar expansion for array components, lower-bound preservation, and parameterized derived type values. `TRANSFER()` folding depends on byte-size characterization and intentionally avoids very large transfers; changing the bound could affect compile-time resource use. Triplet subscript generation must avoid zero stride and must correctly use default bounds from symbols. Coarray folding touches `STAT=` and `TEAM=` expressions but does not make coarrays constant.

## Test/Build Signals

Tests should cover constant structure constructors with pointer, allocatable, scalar-expanded, array, and PDT components; constant array references with scalar and triplet subscripts; substring bound folding; implied-do index substitution; coarray ref expression folding; `TRANSFER` of scalar and array constants, character molds, `SIZE=`, BOZ literal extension warnings, and nonconstant fallback. Build signals include successful instantiation/linking of `ExpressionBase<SomeDerived>` and `ExpressionBase<SomeType>`.
