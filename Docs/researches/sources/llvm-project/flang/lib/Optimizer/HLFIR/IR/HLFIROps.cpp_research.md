# Research: sources/llvm-project/flang/lib/Optimizer/HLFIR/IR/HLFIROps.cpp

## Purpose
`HLFIROps.cpp` implements custom HLFIR operation builders, parsers/printers, verifiers, memory effects, and canonicalizations. It is the main semantic enforcement point for high-level FIR operations before they are simplified, bufferized, or lowered to FIR.

## Important APIs and Data Structures
- Shared helpers include `getIntrinsicEffects`, `areMatchingTypes`, declare output-type computation, designator parsing/printing, type-parameter verification, and intrinsic result/argument verification helpers.
- Core operation implementations cover `AssignOp`, `DeclareOp`, `DesignateOp`, `ParentComponentOp`, `AssociateOp`, `EndAssociateOp`, `AsExprOp`, `ElementalOp`, `ApplyOp`, `NullOp`, `DestroyOp`, `CopyInOp`, `ShapeOfOp`, `GetExtentOp`, `RegionAssignOp`, `YieldOp`, `ElementalAddrOp`, ordered assignment tree interfaces, forall/where mask operations, character extremum operations, and `EvaluateInMemoryOp`.
- Intrinsic operations implemented here include logical reductions (`AllOp`, `AnyOp`, `CountOp`), character operations (`ConcatOp`, `CmpCharOp`, `CharTrimOp`, `IndexOp`, `SetLengthOp`, `GetLengthOp`, `CharExtremumOp`), numeric reductions (`ProductOp`, `SumOp`, `MaxvalOp`, `MinvalOp`, `MaxlocOp`, `MinlocOp`), and array operations (`DotProductOp`, `MatmulOp`, `TransposeOp`, `MatmulTransposeOp`, `CShiftOp`, `EOShiftOp`, `ReshapeOp`).
- `useStrictIntrinsicVerifier` gates stricter intrinsic checks behind a command-line option.
- Generated operation class bodies are included from `HLFIROps.cpp.inc`.

## Control Flow
Most operations follow the same pattern: builder overloads normalize operands and result types, verifier methods enforce Fortran-specific operand/result invariants, memory-effect methods describe reads, writes, allocation, free, and volatility, and canonicalizers fold simple shape/length/index cases. `DeclareOp` computes the HLFIR-facing variable type from the FIR memory type, explicit lower bounds, dynamic extents, dynamic type parameters, volatility flags, and box attributes, then delegates most variable checks to `FortranVariableOpInterface`.

`DesignateOp` parsing and verification handle components, subscripts, substrings, complex parts, shape, and type parameters. Intrinsic verifiers inspect operand element types, ranks, masks, dimensions, back arguments, and result shape/type consistency. Region-like operations verify terminators and yield types for assignments, elementals, forall, where, and cleanup regions.

## Dependencies
The file depends on HLFIR op/dialect headers, FIR op support and type helpers, FIR context support, MLIR builders, builtin attributes/types, parser/printer utilities, side-effect interfaces, LLVM command-line support, and generated HLFIR op definitions.

## Integration Points
The operation semantics here are consumed by HLFIR optimization, bufferization, ordered assignment lowering, intrinsic lowering, and FIR conversion passes. Memory effects feed alias/scheduling decisions. `DeclareOp` integrates directly with FIR variable interfaces, FIR volatility support, CUF data attributes, dummy argument metadata, and storage overlays.

## Risks
- The file contains many semantic checks, and some are gated by `-strict-intrinsic-verifier`, so default pipelines may accept IR that stricter tests reject.
- Verifiers often assume TableGen has already enforced broad operand classes; malformed IR may reach casts that assert.
- Memory effects are conservative for descriptors, derived type assignment, realloc, and volatile entities; this is safe but can limit optimization.
- Character length mismatch is sometimes tolerated to avoid failing on dead code after constant propagation, so later passes must still preserve valid live semantics.
- Region cleanup and ordered assignment invariants are subtle; incorrect yield or terminator behavior can lead to double cleanup, missed cleanup, or wrong assignment scheduling.

## Test/Build Signals
Build depends on `HLFIROpsIncGen`, FIR dialect support, and side-effect interfaces. Useful tests include parser/printer round trips, verifier-negative cases for declare/designate/intrinsic ops, memory-effect checks, canonicalization checks for `shape_of`, `forall_index`, and `get_length`, and transform tests that exercise region assignment, elemental, associate/end-associate, and intrinsic lowering.
