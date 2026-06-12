# Research: sources/llvm-project/flang/lib/Optimizer/Transforms/AnnotateConstant.cpp

## Purpose
`AnnotateConstant.cpp` implements a pass that records constant-like FIR operands on FIR operations. The annotation protects or guides later canonicalization by preserving information about original constant operands that may otherwise be merged or obscured.

## Important APIs/Data Structures
The pass type is `AnnotateConstantOperands`, exposed by `fir::createAnnotateConstantOperandsPass`. It walks operations in the loaded `fir` dialect and writes the `canonicalize_constant_operands` attribute as an `ArrayAttr`. Operand entries are the defining `arith.constant` value attribute, an `fir.address_of` symbol attribute, or `UnitAttr` for nonconstant operands.

## Control Flow
`runOnOperation` gets the loaded FIR dialect, walks the current operation, filters to FIR operations, scans operands, records attributes for constant/address operands, and sets the annotation only if at least one operand was constant-like.

## Dependencies
The file depends on FIR dialect/ops, generated pass definitions, MLIR builtin attributes, and `arith::ConstantOp` through FIR op headers. It assumes the FIR dialect is already loaded in the context.

## Integration Points
The pass integrates with canonicalization-sensitive FIR pipelines by attaching metadata directly to FIR operations. Consumers can read `canonicalize_constant_operands` without re-walking operand definitions.

## Risks
The pass only annotates operations whose dialect pointer equals the loaded `fir` dialect, so constants on other dialect operations are ignored. It only looks through direct defining operations and does not fold constants through casts or aliases. If the FIR dialect is not loaded, no operations match.

## Test/Build Signals
Tests should check mixed operands, `arith.constant`, `fir.address_of`, nonconstant placeholders, operations with no constant operands, and non-FIR operations. Build coverage is provided by FIR dialect and pass-generation dependencies.
