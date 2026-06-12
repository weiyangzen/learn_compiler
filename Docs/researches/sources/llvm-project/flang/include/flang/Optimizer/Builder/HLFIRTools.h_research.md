# Research: sources/llvm-project/flang/include/flang/Optimizer/Builder/HLFIRTools.h

## Purpose
`HLFIRTools.h` declares utilities for treating MLIR values as typed Fortran entities in HLFIR and for translating between HLFIR entities and lower-level FIR `ExtendedValue` forms. It supports entity inquiry, declaration generation, shape/length analysis, elemental expression inlining, loop-nest generation, no-alias assignment, temporaries, and conversions.

## Important APIs/Data Structures
`hlfir::Entity` wraps `mlir::Value` and provides Fortran-oriented predicates for value/variable, mutable box, procedure, array rank, scalar, polymorphic, character, intrinsic type, lower bounds, optionality, allocatable/pointer status, contiguity, base extraction, and box type construction. `EntityWithAttributes` strengthens the guarantee that declaration attributes are visible. Other important declarations include `translateToExtendedValue`, `genDeclare`, `genAssociateExpr`, `genVariableRawAddress`, `genVariableBoxChar`, `genVariableBox`, `derefPointersAndAllocatables`, `getElementAt`, `genBounds`, `genShape`, `genExtent`, `genLBound`, `genLengthParameters`, `genElementalOp`, `LoopNest`, `genLoopNest`, `genLoopNestWithReductions`, `inlineElementalOp`, `genNoAliasAssignment`, temporary creation, conversion helpers, and contiguity predicates.

## Control Flow
Consumers generally wrap an HLFIR value in `Entity`, query its Fortran properties, then either translate it to FIR, compute shape/length information, or generate new HLFIR/FIR operations. Array operations flow through shape/extents, loop-nest construction, element designation/loading, scalar assignment, and optional cleanup. Elemental operations can be generated as HLFIR expression ops or inlined at specific one-based indices.

## Dependencies
The header depends on `BoxValue.h`, FIR ops, `FortranVariableInterface`, HLFIR dialect/ops, `FirOpBuilder`, MLIR `IRMapping`, and Flang rank constants. It also relies on FIR type classification helpers and HLFIR type predicates.

## Integration Points
This is the primary bridge between high-level Fortran expression lowering and FIR generation. It integrates with assignment lowering, intrinsic lowering, HLFIR optimization passes, array expression materialization, WHERE masking, OpenMP worksharing loop emission, and temporary cleanup management.

## Risks
The risk is semantic drift between HLFIR entity metadata and FIR values. Losing lower bounds, type parameters, optional status, or polymorphic dynamic type can produce valid-looking but wrong IR. Inlining elemental expressions must respect temporaries and finalization; no-alias assignment assumes alias analysis has already proven safety.

## Test/Build Signals
Good signals are HLFIR/FIR tests for array expressions, elemental operations, WHERE, character and derived type parameters, pointer/allocatable dereference, no-alias assignment, lower-bound preservation, and temporary cleanup. Build failures flag API drift in HLFIR ops or `FortranVariableOpInterface`; runtime failures often show as wrong array bounds or missing finalization.
