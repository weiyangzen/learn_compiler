# Research: sources/llvm-project/flang/lib/Evaluate/fold-matmul.h

## Purpose

This header implements constant folding for the transformational intrinsic `MATMUL` for integer, unsigned, real, complex, and logical element types. It is included by type-specific folding files so each category can dispatch `matmul` to a shared implementation.

## Important APIs/Data Structures

- `FoldMatmul<T>(FoldingContext &, FunctionRef<T> &&)` is the only public helper in the header.
- `Folder<T>` is used to fold both matrix/vector operands into `Constant<T>` values.
- `Constant<T>` supplies rank, shape, lower bounds, subscripted access, and element storage.
- `ConstantSubscripts` tracks current source and result subscripts.
- `typename Constant<T>::Element` abstracts the scalar operation set for each type category.

## Control Flow

`FoldMatmul()` copies the two actual arguments, folds both through `Folder<T>`, and returns the original intrinsic reference if either operand is not constant. It then checks rank constraints: each operand must be rank one or two, and at least one must be rank two. The shared extent is `A`'s last dimension and `B`'s first dimension; a mismatch emits a diagnostic and returns an invalid intrinsic.

For constant operands, the function computes result rows and columns from vector/matrix rank, iterates column-major result positions, initializes source subscripts from each operand lower bound, and performs a dot product across the common extent. Category-specific accumulation uses real/complex multiply-add with real flags, signed integer multiplication/addition with overflow tracking, unsigned arithmetic, or logical `OR(AND(...))`. The result shape omits dimensions corresponding to vector operands, matching Fortran `MATMUL` rank rules.

## Dependencies

This header includes `fold-implementation.h` and uses `Folder<T>`, `FoldingContext`, diagnostics, `MakeInvalidIntrinsic()`, `Constant<T>`, scalar arithmetic APIs, `RealFlag`, and the global `useKahanSummation` policy. It is consumed by integer, real, logical, and likely complex folding dispatch code.

## Integration Points

Type-specific intrinsic folders call `FoldMatmul(context, std::move(funcRef))` when they see the `matmul` intrinsic. The helper shares overflow warning behavior with reduction-style folds and uses the same constant data model as `DOT_PRODUCT` in `fold-reduction.h`. It is a header-only template so all type categories instantiate only where included.

## Risks

The nested loops must preserve Fortran element ordering and lower-bound handling. Shape derivation for vector-matrix and matrix-vector cases is compact but easy to break if rank assumptions change. Overflow reporting differs by category: real/complex warnings are based on `RealFlag::Overflow`, integer warnings inspect multiplication and addition, and unsigned arithmetic does not warn. Since `useKahanSummation` is globally false, changing it would affect numeric reproducibility relative to runtime.

## Test/Build Signals

Tests should cover all legal rank combinations, vector-vector rejection through intrinsic checks, extent mismatch diagnostics, integer overflow warnings, real/complex overflow warnings, logical matrix multiplication semantics, non-one lower bounds, and empty dimensions. Build signals are template instantiation success in all including type-specific folding translation units.
