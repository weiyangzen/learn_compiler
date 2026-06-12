# Research: sources/llvm-project/flang/lib/Optimizer/OpenMP/GenericLoopConversion.cpp

## Purpose
This pass converts generic OpenMP `omp.loop` operations into concrete OpenMP constructs such as `omp.simd`, `omp.wsloop`, `omp.distribute`, or composite `parallel/distribute/wsloop` nests. It also hoists reductions from nested `teams loop` constructs onto the enclosing `omp.teams` when required by combined-directive semantics.

## Important APIs and Data Structures
- `GenericLoopConversionPattern` rewrites `omp::LoopOp` and classifies it as standalone, teams-loop, or parallel-loop.
- `ReductionsHoistingPattern` rewrites `omp::TeamsOp` in place when it directly nests a reducing `omp.loop`.
- `GenericLoopConversionPass` configures full dialect conversion.
- Helpers include `teamsLoopCanBeParallelFor`, `rewriteToSingleWrapperOp`, `rewriteToDistributeParallelDo`, and `populateReductionClauseOps`.

## Control Flow
The loop conversion pattern first rejects unsupported clauses such as `order`, then classifies the parent context. Standalone loops become SIMD, worksharing, or distribute based on `bind`; parallel-nested loops become `omp.wsloop`; teams-nested loops either become composite `parallel/distribute/wsloop` if nested contents permit it or become `omp.distribute` after transferring reduction block-argument uses to the teams operation.

The reductions-hoisting pattern finds a direct nested loop with reductions inside `omp.teams`, copies reduction metadata and operands to the teams op, inserts teams reduction block arguments, and rewires the loop reduction operands to those new arguments. The pass marks `omp.loop` legal only when support checking fails, so supported loops are required to be converted.

## Dependencies
The file depends on Flang OpenMP utility helpers for entry-block generation, MLIR func/OpenMP dialects, IR mapping, dialect conversion, and standard C++ optional/type traits.

## Integration Points
It normalizes OpenMP generic loops for later OpenMP lowering/codegen passes that expect concrete constructs. It interacts with earlier lowering that represents combined/composite directives using `omp.loop` nested in teams or parallel regions.

## Risks
The transformation encodes specific OpenMP 5.2 combined-directive semantics. `teamsLoopCanBeParallelFor` conservatively rejects nested worksharing loops and non-OpenMP runtime calls, affecting generated parallelism. Reduction hoisting currently assumes at most one relevant nested loop, with a TODO for coalescing multiple loops. Unsupported clauses intentionally cause conversion failure.

## Test and Build Signals
The pass builds in `FlangOpenMPTransforms`. Tests should cover standalone loop bindings, parallel loop conversion, teams loop conversion to distribute and distribute-parallel-do, nested calls that inhibit parallel-for mapping, reduction hoisting into teams, unsupported `order` diagnostics, and recursive nested loop rewriting.
