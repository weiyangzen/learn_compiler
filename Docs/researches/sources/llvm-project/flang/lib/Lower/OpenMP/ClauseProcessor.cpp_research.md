# Research: sources/llvm-project/flang/lib/Lower/OpenMP/ClauseProcessor.cpp

## Purpose
`ClauseProcessor.cpp` implements most typed OpenMP clause lowering for Flang. It converts `omp::clause::*` payloads into MLIR OpenMP dialect operand bundles, attributes, map info operations, reduction metadata, copy functions, iterator operands, and privatization-adjacent lists used by construct lowering.

## Important APIs/Data Structures
- Implements `ClauseProcessor::process*` methods declared in `ClauseProcessor.h`.
- Uses MLIR OpenMP operand structs such as `AlignClauseOps`, `MapClauseOps`, `ReductionClauseOps`, `PrivateClauseOps`-adjacent reduction/copyprivate outputs, and loop-related clause structs.
- Important helper types include `DefaultMapsTy`, `IteratorRange`, `Object`, `ObjectList`, `OmpMapParentAndMemberData`, `DeclareTargetCaptureInfo`, and `ReductionProcessor`.
- Static helpers translate schedule/reduction/depend/proc-bind/bind enums, lower iterator ranges into `omp.iterator`, build allocation/copy helpers, and create map info operations.

## Control Flow
Each `process*` method first searches the clause list through `findUniqueClause` or `findRepeatableClause`. Simple clauses write a single attribute or value and return. Expression-bearing clauses lower expressions through `AbstractConverter::genExprValue` and `StatementContext`. Repeatable object-list clauses iterate over `ObjectList` and append MLIR values or attributes to result vectors.

More complex flows include:
- `processAffinity` and `processDepend` optionally lower iterator modifiers into `omp.iterator` regions and compute iterated element addresses.
- `processCopyin` clones host-associated threadprivate variables and emits a barrier after copies.
- `processCopyprivate` creates private helper functions through `createCopyFunc` for runtime copyprivate transfer.
- `processMap`, `processMotionClauses`, `processHasDeviceAddr`, `processIsDevicePtr`, `processUseDeviceAddr`, and `processUseDevicePtr` all route through `processMapObjects`, which gathers bounds, creates `omp.map_info`, handles derived-type members, parent/child map insertion, and mapper symbol selection.
- `processReduction`, `processTaskReduction`, and `processInReduction` delegate declaration lookup/generation to `ReductionProcessor`.

## Dependencies
The file depends on clause definitions, OpenMP lowering utilities, expression-to-value and HLFIR conversion, FIR builder/type helpers, PFT loop helpers, reduction support, OpenMP dialect operation structs, LLVM OpenMP enums, target feature attributes, and semantic symbol/type utilities.

## Integration Points
Construct lowering uses `ClauseProcessor` to populate operation operand structs before creating MLIR OpenMP operations. Map processing integrates with OpenMP mapper generation and target-region capture handling. Reduction processing integrates with `omp.declare_reduction` generation. Depend/affinity iterator lowering relies on utility helpers for iterator element coordinates. Copyprivate and copyin integrate with host association and threadprivate runtime semantics.

## Risks
The file contains many feature-specific TODOs: allocator `align`, device `ancestor`, `depend depobj`, map iterator modifiers, motion iterator modifiers, unsupported reductions, task reduction gaps, and last-mile mapper restrictions. `processMapObjects` is high risk because derived-type member mapping, implicit mapper synthesis, parent/member indices, and directive-specific defaults interact. Iterator lowering currently supports selected object forms and manually avoids some HLFIR paths because iterator IVs are value-backed, not memory-backed. Several methods assume semantic validation has already rejected illegal duplicates or bad combinations.

## Test/Build Signals
Build coverage requires MLIR OpenMP dialect operand structs and Flang HLFIR/FIR lowering APIs. Tests should exercise simple unique clauses, repeatable object-list clauses, schedule/order/proc-bind enum translation, copyin/copyprivate behavior, depend and affinity iterator forms, map clauses with derived types and mappers, target data motion clauses, defaultmap collection, reductions, and OpenMP-version-sensitive linear defaults. Unsupported paths should have diagnostics tests for the TODOs.
