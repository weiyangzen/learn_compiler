# Research: sources/llvm-project/flang/lib/Lower/HlfirIntrinsics.cpp

## Purpose

`HlfirIntrinsics.cpp` lowers selected transformational and character intrinsics directly to HLFIR intrinsic operations. It provides a small class hierarchy that normalizes prepared actual arguments, handles dynamic optional arguments where supported, computes HLFIR expression result types, emits the appropriate `hlfir::*Op`, and returns an `hlfir::EntityWithAttributes`.

This file is a fast path for intrinsics that have first-class HLFIR operations, such as reductions, location intrinsics, shifts, reshape, transpose, character min/max/trim, `index`, and `len`.

## Important APIs and Data Structures

- `Fortran::lower::lowerHlfirIntrinsic(...)`: public dispatcher from intrinsic name to an HLFIR lowering implementation, returning `std::nullopt` when the intrinsic is unsupported here.
- `HlfirTransformationalIntrinsic`: base class holding the builder, location, cleanup functions, argument normalization helpers, and result type computation.
- `HlfirReductionIntrinsic<OP, HAS_MASK>`: shared lowering for `sum`, `product`, `maxval`, `minval`, `any`, and `all`.
- `HlfirMinMaxLocIntrinsic<OP>`: shared lowering for `minloc` and `maxloc`.
- `HlfirProductIntrinsic<OP>`: shared lowering for `matmul` and `dot_product`.
- Dedicated lowering classes for `transpose`, `count`, character extrema, `trim`, `cshift`, `eoshift`, `reshape`, `index`, and `len`.
- `PreparedActualArguments` and `PreparedActualArgument`: carry already prepared actuals, optional presence information, and methods to materialize actual entities.
- `fir::IntrinsicArgumentLoweringRules`: tells this file whether each argument is lowered as a box, value, inquired entity, or dynamically optional.

Core helpers include `loadBoxAddress`, `loadOptionalValue`, `loadTrivialScalar`, `getOperandVector`, and `computeResultType`.

## Control Flow

`lowerHlfirIntrinsic` dispatches by intrinsic name. For recognized names, it constructs a lowering class and calls its `lower` method. `lower` invokes the subclass-specific `lowerImpl`, then runs any cleanup functions collected while translating HLFIR entities to FIR extended values.

Argument normalization is centralized in `getOperandVector`. Without argument-lowering rules, arguments are loaded as trivial scalars. With rules, box arguments use `loadBoxAddress`; dynamically optional value arguments use `loadOptionalValue`; inquired arguments keep their base; other designators dereference pointers and allocatables before use. Missing optional actuals are represented as empty `mlir::Value`.

Result types are computed by normalizing FIR sequence or character result types into `hlfir::ExprType` when needed. This lets HLFIR intrinsic ops represent expression results with shape, element type, and polymorphism metadata.

Each subclass then applies intrinsic-specific operand tweaks. Reductions load `dim` scalar values and optionally pass masks. `minloc`/`maxloc` load `dim` and `back`. `cshift` and `eoshift` default dynamically absent `dim` to one. `eoshift` also adjusts scalar boundary type for logical and unsigned integer cases. `transpose` computes an expression result type and propagates known character length from the argument when the statement result type is imprecise. `index` ignores the optional kind operand because it is already reflected in the result type. `len` reads character length directly from the first prepared argument.

## Dependencies

The file depends on FIR builder APIs, HLFIR dialect operations, HLFIR tools, FIR intrinsic argument lowering rules, FIR/HLFIR type utilities, mutable box and box-value helpers, and MLIR value/type classes. It also uses `fir::factory` helpers for zero values and `TODO` for unsupported dynamic optional lowering forms.

It does not parse semantic expressions directly; it consumes already prepared actual arguments from upstream intrinsic-call lowering.

## Integration Points

- Intrinsic call lowering can ask this file to lower an intrinsic into HLFIR before falling back to generic FIR/runtime lowering.
- HLFIR expression production integrates with later HLFIR transformations and destruction of expression temporaries.
- Dynamic optional argument handling depends on `PreparedActualArgument::handleDynamicOptional()` and `getIsPresent()`.
- Box creation and cleanup integrate with `hlfir::translateToExtendedValue`, `builder.createBox`, and stored cleanup callbacks.
- The emitted operations are HLFIR dialect ops such as `hlfir::SumOp`, `ProductOp`, `MaxvalOp`, `MinlocOp`, `MatmulOp`, `CShiftOp`, `EOShiftOp`, `ReshapeOp`, `IndexOp`, and character-specific ops.

## Risks

- Only a selected intrinsic set is supported. Unsupported names return `std::nullopt`, so callers must keep fallback behavior intact.
- Dynamic optional handling is incomplete for some lowering modes; non-box, non-value dynamically optional arguments can reach a `TODO`.
- `loadOptionalValue` substitutes zero for absent scalar values, which is only valid where the later operation or selection semantics make that safe.
- `transpose` shape handling must remain aligned with how statement result type encodes rank and dimensions.
- The comment in `lowerHlfirIntrinsic` notes derived-type intrinsic results that may need finalization; not every HLFIR intrinsic result has finalization fully handled here.
- Type fixups in `eoshift` are narrow but important; missing a boundary conversion can create verifier errors or wrong semantics for logical/unsigned cases.
- Cleanup functions run immediately after op creation in `lower`; changing ownership of translated entities could invalidate this timing.

## Test and Build Signals

Good test coverage should include FIR/HLFIR checks for each dispatched intrinsic name, with and without optional arguments where supported. Specific signal cases include reductions with `dim`/`mask`, `minloc`/`maxloc` with `back`, `cshift` and `eoshift` absent optional `dim`, `eoshift` logical and unsigned scalar boundary conversion, character `min`/`max`/`trim`, `index` kind handling, and `len` on dynamic character entities.

Build signals include successful MLIR verification of emitted HLFIR ops, no dangling cleanup-dependent values, and continued fallback behavior for intrinsics returning `std::nullopt`.
