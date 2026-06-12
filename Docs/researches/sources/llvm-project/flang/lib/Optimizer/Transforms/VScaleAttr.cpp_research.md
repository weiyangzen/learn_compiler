# Research: sources/llvm-project/flang/lib/Optimizer/Transforms/VScaleAttr.cpp

## Purpose

This file implements a pass that attaches an LLVM `vscale_range` function attribute to FIR `func.func` definitions. The attribute is intended for scalable vector code generation, particularly on Arm targets that support scalable vector operations.

## Important APIs and data structures

The pass class is `VScaleAttrPass`, derived from `fir::impl::VScaleAttrBase`. It accepts `fir::VScaleAttrOptions` containing `vscaleMin` and `vscaleMax`.

The helper `getLlvmFuncPropertyAttrName` prefixes LLVM function property attributes with `llvm.` so `convert-func-to-llvm` transfers them to `llvm.func`.

The pass creates `mlir::LLVM::VScaleRangeAttr` using 32-bit integer attributes.

## Control flow

`runOnOperation` gets the current `mlir::func::FuncOp`, validates that `vscaleMin` is a nonzero power of two, and validates that `vscaleMax` is either zero or a power of two greater than or equal to `vscaleMin`. Invalid options emit an error on the function and signal pass failure.

For valid options, the pass constructs the LLVM function operation name, obtains the LLVM vscale-range attribute name, prefixes it for func-to-LLVM conversion, and sets the `llvm.vscale_range`-style attribute on the function.

## Dependencies

The file includes several FIR and runtime headers, but the active implementation primarily depends on FIR pass definitions, MLIR func operations through the pass base, LLVM dialect attributes, LLVM math helpers, and debug logging.

## Integration points

This pass should be target-gated by the driver or pipeline configuration. It is useful before FIR/function-to-LLVM conversion so the prefixed attribute can be propagated onto the resulting LLVM function. Downstream LLVM vector codegen uses the attribute to constrain scalable vector length assumptions.

## Risks

Applying the attribute with incorrect target assumptions or values can mislead later vector code generation. The pass validates power-of-two constraints but does not check target features itself. `vscaleMax = 0` is accepted as unbounded maximum, matching LLVM attribute semantics.

The file includes many unused headers relative to the current implementation, which can obscure the pass's real dependency surface and slightly affect compile time.

## Test and build signals

Tests should cover valid bounded and unbounded ranges, invalid non-power-of-two minimum, invalid maximum below minimum, and attribute spelling after func-to-LLVM conversion. Build signals include LLVM dialect registration and generated pass options.
