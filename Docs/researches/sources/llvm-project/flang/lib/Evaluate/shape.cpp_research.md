# Research: sources/llvm-project/flang/lib/Evaluate/shape.cpp

## Purpose

`shape.cpp` implements Flang's expression shape analysis helpers: determining ranks, extents, lower and upper bounds, coarray cobounds, array constructor shape conversion, intrinsic result shapes, and basic conformance checks. It is the central evaluator-side logic that turns semantic object metadata and expression trees into `Shape` values made from optional extent expressions.

## Important APIs and Data Structures

- `Shape`, `MaybeExtentExpr`, `ExtentExpr`, `ConstantSubscripts`, and `Constant<ExtentType>` represent known and partially known array extents.
- `GetShapeHelper` traverses symbols, designators, array references, procedure calls, actual arguments, and expression variants to infer result shape.
- Bound helpers include `GetRawLowerBound()`, `GetLBOUND()`, `GetRawUpperBound()`, `GetUBOUND()`, `GetExtent()`, `GetLCOBOUND()`, and `GetUCOBOUND()`.
- Conversion helpers include `AsExtentArrayExpr()`, `AsConstantShape()`, `AsConstantExtents()`, `AsShape()`, and `Fold()` overloads for shapes.
- `CountTrips()` computes the extent of triplet subscripts, and `GetSize()` multiplies extents into total element counts.
- `CheckConformance()` reports rank/extent mismatches for shape-compatible operands, while `IncrementSubscripts()` advances one-based constant subscripts over extents.

## Control Flow

Shape queries usually enter through `GetShapeHelper::operator()`. For object symbols it uses semantic shape specs, implied-shape initializers, descriptor inquiries, or association metadata. For components and array refs it preserves base ranks when scalar components are selected and computes extents for triplet or vector subscripts. For procedure calls it handles elemental calls by selecting an actual array argument shape, then special-cases many intrinsics whose result shapes can be derived without lowering.

Bounds flow from declared `ShapeSpec` data when explicit and scope-invariant. If the object is descriptor-backed, bounds and extents are represented with `DescriptorInquiry`. UBOUND and raw upper-bound helpers combine lower bound plus extent when direct upper bounds are not safely reusable. Triplets default omitted lower/upper bounds from LBOUND/UBOUND and call `CountTrips()`.

Intrinsic result shape logic covers reductions with `DIM=`, location intrinsics, `matmul`, `pack`, `reshape`, `spread`, `transfer`, `transpose`, `this_image`, cobounds, `shape/lbound/ubound`, `cshift/eoshift`, `unpack`, and NULL-like intrinsics. If only rank is known, it returns a `Shape` of unknown extents rather than failing.

## Dependencies

This file depends on `flang/Evaluate/shape.h`, folding, intrinsics probing, expression/type utilities, semantic symbol and shape metadata, parser diagnostics, and procedure characteristics. It uses `IsDescriptor()`, `IsAssumedRank()`, `ResolveAssociations()`, `IsScopeInvariantExpr()`, `IsSafelyCopyable()`, and `characteristics::TypeAndShape` from neighboring evaluator/semantic layers.

## Integration Points

The shape helpers feed constant folding, semantic checks, intrinsic folding, lower-bound/upper-bound intrinsic handling, elemental call validation, assignment/conformance diagnostics, and lowering decisions that need descriptor inquiries. They integrate tightly with `variable.cpp` for designator rank/LEN semantics and `type.cpp` for descriptor classification and byte-size computation in `TRANSFER`.

## Risks

Lower-bound semantics are conservative because Fortran requires LBOUND to become 1 for empty dimensions in some cases. Re-evaluating non-constant associate-selector bounds later can be wrong if intervening statements changed operands, so the code switches to descriptor inquiries. Intrinsic special cases must preserve rank even when extents are unknown. The `PACK`, `SPREAD`, and `TRANSFER` branches synthesize nested intrinsic calls and folded expressions, so target type sizes, zero-size cases, and division-by-zero avoidance are important.

## Test and Build Signals

Build signals are successful compilation of `FortranEvaluate` and users of `shape.h`. Behavioral signals include correct folding of `SHAPE`, `LBOUND`, `UBOUND`, reductions with `DIM=`, `MATMUL`, `RESHAPE`, `SPREAD`, `PACK`, `TRANSFER`, array sections with triplets/vector subscripts, assumed-rank/assumed-size dummies, associate/select-rank entities, coarray cobounds, and conformance diagnostics for mismatched ranks or constant extents.
