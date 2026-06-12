# Research: sources/llvm-project/flang/include/flang/Optimizer/OpenACC/Support/FIROpenACCOpsInterfaces.h

## Purpose
`FIROpenACCOpsInterfaces.h` declares external operation interface models that let MLIR OpenACC infrastructure understand FIR and HLFIR operations.

## Important APIs/data structures
Important models include `PartialEntityAccessModel`, specializations for `fir::DeclareOp` and `hlfir::DeclareOp`, `AddressOfGlobalModel`, `GlobalVariableModel`, `IndirectGlobalAccessModel`, `OutlineRematerializationModel`, `OffloadRegionModel`, `OperationMoveModel`, and `ReductionInitOpFortranObjectViewModel`.

## Control flow
These are external model declarations. Once registered, OpenACC interface dispatch calls methods such as `getBaseEntity`, `isCompleteView`, `getSymbol`, `getReferencedSymbols`, `isRematerializationCandidate`, `getOffloadRegion`, `canMoveFromDescendant`, `canMoveOutOf`, `getViewSource`, and `getViewOffset`.

## Dependencies
The header depends on FIR operation move interfaces, FIR ops, Fortran variable interfaces, MLIR OpenACC interfaces, and forward declarations for FIR/HLFIR operations.

## Integration points
Registration happens through OpenACC extension registration. OpenACC outlining, mapping, global analysis, rematerialization, and movement legality use these models to treat FIR/HLFIR operations correctly.

## Risks
External models are only active when registered in the dialect registry. Incorrect movement or rematerialization answers can cause illegal code motion across OpenACC regions or force impossible outlining arguments.

## Test/build signals
Build coverage comes from interface model implementations and extension registration. Behavioral tests should cover partial entity mapping, FIR global symbol discovery, outlining rematerialization, offload region discovery, and operation movement around OpenACC ops.
