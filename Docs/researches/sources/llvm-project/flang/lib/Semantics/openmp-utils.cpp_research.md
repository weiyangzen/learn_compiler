# Research: sources/llvm-project/flang/lib/Semantics/openmp-utils.cpp

## Purpose

`openmp-utils.cpp` implements shared OpenMP semantic utilities. It covers scope classification, OpenMP object and argument symbol extraction, expression value helpers, contiguity and storage-overlap analysis, assignment classification, map-type classification, data-environment and loop-transformation queries, and a substantial loop-sequence model used to validate OpenMP canonical loop nests and transformations.

## Important APIs/Data Structures

- Scope helpers: `GetScopingUnit`, `GetProgramUnit`.
- Parser/evaluate bridges: `GetActionStmt`, `GetObjectSymbol`, `GetArgumentSymbol`, `GetEvaluateExpr`, `GetDynamicType`, `GetIntValueFromExpr`, `MakeEvaluateExpr`.
- Symbol predicates: `IsCommonBlock`, `IsVariableListItem`, `IsExtendedListItem`, `IsTypeParamInquiry`, `IsStructureComponent`, `IsPrivatizable`, `GetHostSymbol`.
- Expression helpers: `GetLogicalValue`, `IsContiguous`, `GetTopLevelDesignators`, `HasStorageOverlap`, `IsAssignment`, `IsPointerAssignment`.
- OpenMP classification helpers: `IsMapEnteringType`, `IsMapExitingType`, `IsLoopTransforming`, `HasDataEnvironment`, `IsFullUnroll`.
- Loop analysis APIs: `LoopControl`, `Reason`, `WithReason<T>`, `GetAffectedNestDepthWithReason`, `GetGeneratedNestDepthWithReason`, `GetAffectedLoopRangeWithReason`, `GetRectangularNestDepthWithReason`, `GetMinimumSequenceCount`, `CollectAffectedDoLoops`, and `LoopSequence`.

## Control Flow

The top section provides small predicates and converters. Most functions unwrap parser variants, inspect resolved symbols or typed expressions, and return simple booleans, optional values, or symbol pointers. The expression helpers use evaluation traversals to find logical constants, top-level designators, array expressions, and possible storage overlap.

Loop-depth control flow starts with directive specifications. `GetAffectedNestDepthWithReason` considers `collapse`/`ordered`, then OpenMP loop-transforming directives such as `flatten`, `interchange`, `nothing`, `stripe`, `tile`, `fuse`, `reverse`, `split`, and `unroll`, returning both a depth and whether a perfect nest is required. `GetGeneratedNestDepthWithReason` computes the depth produced by a transformation. `CollectAffectedDoLoops` builds a `LoopSequence` and walks it while accounting for nested transformations that consume and produce loop levels.

`LoopSequence` recursively models a block as either a loop nest or a loop sequence. Construction creates child sequences for DO constructs and OpenMP loop constructs while recording invalid and opaque intervening code. `precalculate` computes length, semantic/perfect depths, and height. Later queries report well-formed sequence/nest status, nested DO CONCURRENT details, loop controls, and rectangularity by checking whether loop bounds or steps reference outer induction variables.

## Dependencies

The file depends on parser OpenMP utilities and parse-tree types, semantic `Scope`, `Symbol`, `SemanticsContext`, expression analysis, evaluation expression/traversal/matching/type/variable utilities, LLVM OpenMP directive metadata, LLVM dense sets and STL helpers, and common wrappers such as `Indirection`, `Reference`, and visitor utilities.

## Integration Points

- OpenMP semantic checkers use the loop-depth and `LoopSequence` APIs for canonical loop-nest, loop-transformation, rectangularity, and affected-loop diagnostics.
- Directive resolution uses affected loop collection and DSA-related symbol predicates to attach or validate semantics for loops.
- The parser/evaluate bridge helpers allow structure checks to reuse expression analysis results from parsed OpenMP clauses and stylized constructs.
- `Reason` accumulates explanatory messages that can later be attached to primary diagnostics, making utility decisions visible to users.
- The data-environment and privatizability predicates are shared guardrails for OpenMP data-sharing checks.

## Risks

- Loop transformation logic is version-sensitive and directive-specific. Defaults for missing clauses, invalid clause arguments, and special cases like full unroll, fuse loop ranges, and DO CONCURRENT legality can alter diagnostics and accepted programs.
- `LoopSequence` caches derived properties during construction. Any mutation of the underlying parse tree after construction would make cached length/depth/height stale.
- Intervening-code validation uses conservative heuristics for scalar assignments, array expressions, executable OpenMP constructs, and transparent compiler directives. Overly broad acceptance or rejection affects canonical loop nest conformance.
- Storage-overlap detection uses symbol-vector and top-level-designator comparisons as a practical approximation. It is not a full alias analysis and intentionally avoids some function-call cases.
- Several TODOs note incomplete handling for transformations such as `split`, `apply`, and some `flatten` cases; reports and diagnostics around those directives may be intentionally incomplete.
- Many helpers accept optional `SemanticsContext *`; without it, integer expression evaluation can fail and callers must handle absent values.

## Test/Build Signals

Strong signals are OpenMP semantic tests for collapse/ordered depths, loop transformations, `fuse` with and without `looprange`, full and partial `unroll`, `tile`/`stripe` sizes, rectangular versus non-rectangular nests, valid and invalid intervening code, DO CONCURRENT version behavior, storage-overlap checks, contiguity decisions, and data-environment detection. Build signals include drift against `openmp-utils.h` declarations and LLVM OpenMP enum changes. Diagnostic tests should inspect attached "because" messages produced by `Reason`.
