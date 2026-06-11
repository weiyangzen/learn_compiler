# Research: sources/llvm-project/clang/lib/Analysis/UninitializedValues.cpp

Source group: `group-004849-7157018aa67b`
Grouped report: `Docs/researches/groups/group-004849-7157018aa67b_research.md`

## `sources/llvm-project/clang/lib/Analysis/UninitializedValues.cpp`
Purpose: implements Clang’s source-level uninitialized-variable dataflow analysis over CFG blocks, including classification of uses vs initializations and diagnostic path reconstruction.

Important symbols/configuration:
- `recordIsNotEmpty` and `isTrackedVar` define which locals are analyzed: local non-global, non-exception, non-init-capture, non-implicit variables of scalar/vector/RVV sizeless builtin type, plus non-empty records.
- `DeclToIndex` maps tracked `VarDecl*` to bitvector slots.
- `Value` lattice: `Unknown`, `Initialized`, `Uninitialized`, `MayUninitialized`; merge is bitwise OR.
- `CFGBlockValues` stores per-block dataflow vectors plus scratch merge state.
- `ClassifyRefs` preclassifies `DeclRefExpr`s as `Init`, `Use`, `SelfInit`, `ConstRefUse`, `ConstPtrUse`, or `Ignore`.
- `TransferFunctions` applies block-local effects, reports through `UninitVariablesHandler`, and reconstructs stronger diagnostics with `getUninitUse`.
- `runUninitializedVariablesAnalysis` drives a forward worklist pass, a pruning prepass (`PruneBlocksHandler`), then a reporting pass over only relevant blocks.

Dependencies:
- Uses Clang AST/CFG/analysis infrastructure, `ForwardDataflowWorklist`, Objective-C no-return modeling, OpenMP directive handling, and LLVM bit/paked vector containers.

Integration role:
- This is the main implementation behind warnings/clients that need definite or possible uninitialized-use information in source CFGs.
- It separates classification, transfer, and reporting so diagnostics can be more precise without paying full reporting cost on all blocks.

Risks:
- Tracking is intentionally limited; many types and escape patterns are excluded.
- Unknown effects are modeled conservatively but unevenly: `returns_twice` initializes everything, `analyzer_noreturn` / implicit ObjC no-return set everything to `Unknown`.
- `VisitDeclStmt` notes a FIXME: variables are not explicitly reset to uninitialized when scope is left and re-entered via jumps.
- Trivial callees can suppress some const-ref/const-ptr use classification (`hasTrivialBody` heuristic).
- Diagnostic strengthening in `getUninitUse` depends on CFG structure and successor visitation; edge cases around loops and unreachable labels are handled conservatively.

Study notes:
- The analysis has three separable layers: tracked-variable selection, ref classification, then block dataflow.
- `ClassifyRefs` is essential because plain AST visitation would mis-handle writes, self-init, const-reference passing, and lvalue contexts.
- `getUninitUse` is the most diagnostic-specific logic: it walks backward over predecessors to distinguish “maybe” from “unavoidable unless dead code.”
