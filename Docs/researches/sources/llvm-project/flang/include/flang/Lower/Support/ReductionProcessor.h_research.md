# Research: sources/llvm-project/flang/include/flang/Lower/Support/ReductionProcessor.h

## Purpose
`ReductionProcessor.h` declares OpenMP reduction lowering utilities and reduction declaration construction for FIR/MLIR.

## Important APIs/Data Structures
- `ReductionProcessor::ReductionIdentifier` enumerates supported reduction operators and intrinsic procedures.
- Callback types `GenInitValueCBTy` and `GenCombinerCBTy` abstract declaration-region generation.
- Static helpers classify by-reference reductions, map procedure/designator/operator forms to reduction identifiers, compute reduction names, identity values, initial values, and scalar combiners.
- Templated `getReductionOperation` creates type-appropriate integer, float, or complex operations.
- `createDeclareReduction*` and `processReductionArguments` create declarations and associate them with OpenMP constructs.

## Control Flow
Reduction lowering classifies the operator, chooses by-value or by-reference handling, creates or looks up a reduction declaration, builds initializer and combiner regions, and appends reduction variables/declaration symbols to construct operands. The templated operation helpers unwrap reference types, branch on integer/real/complex categories, and instantiate the selected MLIR op.

## Dependencies
The header depends on OpenMP clause models, FIR builder/types, parser and semantic symbols/types, MLIR OpenMP declare reduction ops, and MLIR locations/types.

## Integration Points
OpenMP construct lowering calls `processReductionArguments` after clause conversion. Private/reduction utility code supplies by-reference init/cleanup. FIR intrinsic reduction enums can also map into the same reduction identifier set.

## Risks
Reduction identity and combiner semantics vary by type and operator, especially for min/max and complex values. Nested wrapper constructs may need `reductionVarCache` to reuse allocations; missing reuse can break operand remapping. Unsupported user-defined or intrinsic reductions must be rejected consistently.

## Test/Build Signals
Tests should cover scalar and array reductions, by-reference boxes, nested DO SIMD/wsloop reductions, integer/real/complex operations, intrinsic procedure reductions, min/max identity values, and user-defined operators.
