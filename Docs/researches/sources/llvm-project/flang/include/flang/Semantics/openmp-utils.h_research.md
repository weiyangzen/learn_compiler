# Research: sources/llvm-project/flang/include/flang/Semantics/openmp-utils.h

## Purpose
Declares shared utilities for OpenMP semantic checks, especially symbol/object classification, expression extraction, integer/logical constant queries, map-type classification, and loop-transformation analysis.

## Important APIs/Data Structures
Key structures include `WithSource<T>`, `SourcedActionStmt`, `LoopControl`, `Reason`, `WithReason<T>`, and `LoopSequence`. Utility functions cover scoping (`GetScopingUnit`, `GetProgramUnit`), OpenMP objects (`GetObjectSymbol`, `IsPrivatizable`, `IsWholeAssumedSizeArray`), expressions (`GetEvaluateExpr`, `GetIntValueFromExpr`, `GetLogicalValue`), mapping (`IsMapEnteringType`, `IsMapExitingType`), and loop metadata (`GetAffectedNestDepthWithReason`, `CollectAffectedDoLoops`).

## Control Flow
Most functions are declarations. Inline/template control flow unwraps parser nodes and optional values. `LoopSequence` construction walks parser execution ranges, creates child sequence nodes, precalculates sequence length/height/depth, and exposes well-formedness and rectangularity checks with attached reasons.

## Dependencies
Depends on parser OpenMP utilities and parse tree nodes, evaluate expression/type classes, semantics tools, `llvm::ArrayRef`, and standard containers.

## Integration Points
Used by OpenMP semantic validators for loop constructs, loop transformations, object lists, map clauses, and diagnostics that need source-backed explanatory messages.

## Risks
Loop-sequence analysis has high specification sensitivity: OpenMP version, `DO CONCURRENT` legality, intervening-code rules, and transformation constructs must remain aligned. The `WithReason` APIs rely on callers preserving and attaching diagnostics.

## Test/Build Signals
OpenMP loop semantic tests should validate canonical loop nests, transformed nests, affected/generated depth, rectangular requirements, invalid intervening code, `DO CONCURRENT` version gating, and map-object classification.
