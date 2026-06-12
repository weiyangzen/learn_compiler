# Research: sources/llvm-project/flang/lib/Evaluate/fold-implementation.h

## Purpose

This header is the core implementation layer for Flang expression folding. It provides the generic `Folder<T>` helper, common `FoldOperation()` overloads, elemental intrinsic folding utilities, transformational intrinsic folders, array constructor folding, elementwise array operation mapping, scalar arithmetic simplifications, conversion folding, and the generic `ExpressionBase<T>::Rewrite()` dispatch. Although it is a header, it contains substantial executable template code shared by the type-specific folding files.

## Important APIs/Data Structures

- `Folder<T>` owns typed constant discovery and intrinsic transformations for a specific evaluated type. Its key entry points are `Folding(Designator<T> &&)`, `Folding(std::optional<ActualArgument> &)`, `GetNamedConstant()`, `ApplySubscripts()`, `ApplyComponent()`, and transformational intrinsic methods such as `CSHIFT`, `EOSHIFT`, `PACK`, `RESHAPE`, `SPREAD`, `TRANSPOSE`, `UNPACK`, and `TRANSFER`.
- `GetHostRuntimeWrapper<TR, TA...>()` adapts host intrinsic wrappers to scalar folding callbacks.
- `FoldElementalIntrinsic()` and `FoldElementalIntrinsicHelper()` fold scalar or array elemental intrinsic calls by extracting constant arguments, validating shapes, iterating elementwise, and packaging a constant result.
- `MakeInvalidIntrinsic()` rewrites a bad intrinsic reference to the intrinsic table invalid name to avoid repeated diagnostics on refolding.
- `FoldMINorMAX()` and `RewriteSpecificMINorMAX()` implement generic and legacy specific min/max handling.
- `ArrayConstructorFolder<T>`, `AsFlatArrayConstructor()`, `MapOperation()`, and `ApplyElementwise()` convert foldable array operations into elementwise scalar operations.
- `FoldOperation()` overloads cover conversion, parentheses, negation, arithmetic, power, conditional expressions, extrema, complex components, array constructors, and function references.

## Control Flow

Folding generally starts with `ExpressionBase<T>::Rewrite()`, which visits the expression variant and forwards typed operations to `FoldOperation()`. Function references are pre-folded argument-by-argument except for `KIND()`, then intrinsic names are dispatched first to generic transformational folders in `Folder<T>` and then to type-specific `FoldIntrinsicFunction()` declarations implemented in other files. Constants are recovered through `Folder<T>::Folding()` by resolving named constants, array references, components, optional argument conversions, and constant subscript vectors.

For array expressions, `ApplyElementwise()` folds operands, obtains shapes, linearizes constant arrays or flat constructors, maps scalar operations across elements, and reshapes results with `FromArrayConstructor()`. Scalar arithmetic folds when operands are constants and emits warnings for overflow, invalid real flags, subnormal flushing, division by zero, and undefined powers.

## Dependencies

This file includes local folding support (`character.h`, `host.h`, `int-power.h`) and numerous public Evaluate headers for constants, expressions, intrinsics, formatting, shape, tools, traversal, and types. It depends on parser messages and semantics symbols/scopes/tools for diagnostics, association resolution, named constants, optional arguments, pointer/allocatable checks, and parameterized derived type context.

## Integration Points

Type-specific folders in `fold-integer.cpp`, `fold-real.cpp`, `fold-logical.cpp`, and likely other sibling files implement the `FoldIntrinsicFunction()` templates declared here. `fold.cpp` supplies structural designator folding and `FoldTransfer()`. `fold-matmul.h` and `fold-reduction.h` are consumers of `Folder<T>`, `FoldElementalIntrinsic()`, `MakeInvalidIntrinsic()`, and the constant packaging behavior. The header is therefore the shared contract tying together expression rewrite, intrinsic dispatch, and constant construction.

## Risks

Template-heavy logic is sensitive to type category differences, especially character length, derived type metadata, optional arguments, BOZ conversion, and array lower bounds. Diagnostics can duplicate unless invalid intrinsics are installed after hard errors. Elementwise folding depends on known shapes and conformability; missed or incorrect shape checks could either fail to fold valid code or fold invalid code. Host runtime wrappers may produce host-dependent behavior, so warnings are used when a wrapper is unavailable. Overflow and real-flag behavior must match target characteristics, including rounding mode and subnormal flushing.

## Test/Build Signals

Important signals are successful template instantiation for all Fortran type/kind combinations and frontend tests for constant expressions. Behavioral coverage should include scalar arithmetic warnings, elemental intrinsic conformance, array constructor implied-do folding, transformational intrinsics (`RESHAPE`, `PACK`, `SPREAD`, `UNPACK`, shifts), min/max rewrites, BOZ conversion, optional argument preservation, and target-dependent real folding. Build failures are likely to surface as template instantiation or missing overload errors in files including this header.
