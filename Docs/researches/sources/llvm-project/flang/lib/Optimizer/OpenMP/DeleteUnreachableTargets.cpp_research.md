# Research: sources/llvm-project/flang/lib/Optimizer/OpenMP/DeleteUnreachableTargets.cpp

## Purpose
This pass removes OpenMP target operations located in unreachable code. It keeps host and device compilation views consistent by deleting target regions that dead-code analysis determines cannot execute.

## Important APIs and Data Structures
- `DeleteUnreachableTargetsPass` derives from generated `DeleteUnreachableTargetsPassBase`.
- `isOperationUnreachable(Operation *, DataFlowSolver &)` queries `dataflow::Executable` state for the containing block.
- The pass uses MLIR `DataFlowSolver`, baseline dataflow analyses, and `omp::TargetOp`.

## Control Flow
`runOnOperation` creates a dataflow solver, loads baseline analyses, initializes and runs the solver on the module, and fails the pass if analysis fails. It then walks all `omp.target` operations, checks the liveness of their containing block, collects unreachable targets, and erases them after traversal.

## Dependencies
The file depends on FIR dialect headers, OpenMP pass declarations, MLIR dataflow/dead-code analysis, func/OpenMP dialects, and MLIR pass infrastructure.

## Integration Points
It is intended for OpenMP pipelines where target regions must be filtered before host/device splitting or code generation. Removing unreachable targets avoids generating device code for dead regions that the host side will never reach.

## Risks
Correctness depends on baseline dead-code analysis precision. If analysis cannot prove a block dead, the target remains. If executable state is missing, the helper treats the operation as reachable. Erasing target ops can affect symbol uses or later assumptions if other metadata still refers to them.

## Test and Build Signals
The pass builds in `FlangOpenMPTransforms`. Tests should include targets in statically unreachable blocks, reachable targets, analysis failure handling if possible, and modules where missing executable state should leave targets intact.
