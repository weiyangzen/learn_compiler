# Research: sources/llvm-project/clang/lib/Analysis/LifetimeSafety/FactsGenerator.cpp

Source group: `group-004847-b17de20714d4`
Grouped report: `Docs/researches/groups/group-004847-b17de20714d4_research.md`

## `sources/llvm-project/clang/lib/Analysis/LifetimeSafety/FactsGenerator.cpp`
- Purpose: lowers AST/CFG events into lifetime analysis facts: loan issuance, origin flow, use/write, expiration, escapes, moves, invalidations, and test points.
- Important symbols: `FactsGenerator::run()` walks CFG elements in post-order block traversal; numerous `Visit*` handlers encode semantics for declarations, casts, calls, assignments, temporaries, lambdas, `new/delete`, conditionals, and constructors; helper routines like `flow`, `handleFunctionCall`, `handleAssignment`, and `issuePlaceholderLoans` are the semantic core.
- Dependencies/integration/risk/study notes: this is the bridge between Clang AST/CFG and the lifetime subsystem’s fact IR, relying on `OriginManager`, `LoanManager`, annotation utilities, and CFG cleanup/lifetime-end elements; risk is high because many behaviors are heuristic or partial (`TODO`/`FIXME` for arrays, deref assignments, placement new details, lambda inner origins, null loans); study this with `Origins.cpp` and `LifetimeAnnotations.cpp` to understand why specific facts are generated.
