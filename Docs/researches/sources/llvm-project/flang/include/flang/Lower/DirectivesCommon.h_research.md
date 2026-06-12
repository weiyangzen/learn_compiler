# Research: sources/llvm-project/flang/include/flang/Lower/DirectivesCommon.h

## Purpose
`DirectivesCommon.h` centralizes lowering utilities shared by OpenACC and OpenMP directive lowering. It provides templated helpers for creating directive-region blocks, extracting directive data operand base addresses, and turning Fortran array/component designators into FIR/MLIR address and bounds information.

## Important APIs/Data Structures
- `createEmptyRegionBlocks<TerminatorOps...>` rewrites PFT evaluation blocks so they belong to the current MLIR region, preserving already-terminated blocks.
- `getDataOperandBaseAddr` wraps `fir::factory::getDataOperandBaseAddr` using converter symbol lookup and optional-symbol detection.
- `genBoundsOps<BoundsOp, BoundsType>` lowers array-section subscripts into directive bounds ops and builds the textual Fortran operand spelling.
- `gatherDataOperandAddrAndBounds<BoundsOp, BoundsType>` is the main data operand analyzer for symbols, array elements/sections, and components.
- `detail::PeelConvert` strips outer type-category-preserving conversions from subscript expressions for cleaner generated names.

## Control Flow
Block creation recurses through nested PFT evaluations, replacing empty blocks under the new region while asserting non-empty blocks end with expected terminators. Bounds generation walks each subscript, detects triplets or scalar indices treated as sections, computes zero-based lower/upper/extent/stride values, emits errors for unsupported vector sections or explicit strides, and creates directive bounds operations. Operand gathering first handles plain symbols, then ranked array elements/sections, then component references, and finally scalar/full-array symbol references, producing `AddrAndBoundsInfo` plus optional default bounds.

## Dependencies
The header depends on lower-level converter interfaces, PFT, statement contexts, OpenACC/OpenMP declarations, FIR builder/factory helpers, HLFIR tools, FIR types, parser/evaluate/semantics utilities, and MLIR OpenACC/OpenMP/SCF/arith values.

## Integration Points
OpenACC and OpenMP lowering use these helpers to turn clause operands into base addresses and bounds metadata. It bridges semantic symbols and parse/evaluate designators to FIR values used by directive dialect operations. The generated bounds are parameterized so both OpenACC and OpenMP-specific bounds op/types can reuse the same logic.

## Risks
The code has many shape/address corner cases: optional boxes, assumed-size last dimensions, character box bounds, allocatable/pointer components, byte strides, and non-default lower bounds. Misclassifying a designator can generate wrong bounds or unwrap descriptors incorrectly. Some unsupported cases deliberately call `emitError` or `report_fatal_error`.

## Test/Build Signals
Coverage should come from Flang OpenACC/OpenMP lowering tests involving array sections, scalar subscripts treated as sections, optional dummy arrays, assumed-size arrays, character operands, and allocatable/pointer components. Build failures would typically show template instantiation or dialect API mismatches because this header contains inline templated lowering logic.
