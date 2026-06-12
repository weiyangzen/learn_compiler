# Research: sources/llvm-project/flang/include/flang/Support/OpenMP-utils.h

## Purpose
Declares common MLIR OpenMP utility support for creating operation entry blocks with clause-defined block arguments.

## Important APIs/Data Structures
`EntryBlockArgs` groups `ArrayRef<mlir::Value>` ranges for clause variables such as `hasDeviceAddrVars`, `hostEvalVars`, `inReductionVars`, `mapVars`, `privVars`, `reductionVars`, `taskReductionVars`, `useDeviceAddrVars`, and `useDevicePtrVars`. `getVars()` concatenates all ranges. `genEntryBlock` creates and populates a region entry block.

## Control Flow
`getVars()` uses `llvm::concat` to present all argument groups as one sequence. `genEntryBlock` is declared here and implemented elsewhere.

## Dependencies
Depends on MLIR builders, regions, values, LLVM `ArrayRef`, and `STLExtras`.

## Integration Points
Used by lowering code that constructs OpenMP MLIR operations with region arguments defined by clauses.

## Risks
The order of concatenated variables is a contract between argument creation and later binding. Adding a new clause-defined argument group requires coordinated updates.

## Test/Build Signals
OpenMP lowering tests with map, reduction, private, use-device, and in-reduction clauses should validate created region argument order and binding.
