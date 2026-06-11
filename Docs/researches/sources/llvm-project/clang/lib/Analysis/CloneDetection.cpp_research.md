# Research: sources/llvm-project/clang/lib/Analysis/CloneDetection.cpp

Source group: `group-004845-9ffad46dea06`
Grouped report: `Docs/researches/groups/group-004845-9ffad46dea06_research.md`

## `sources/llvm-project/clang/lib/Analysis/CloneDetection.cpp`
- Purpose: implements AST-based clone detection for statement sequences, especially Type II clones that ignore identifiers/literals while preserving structure.
- Important symbols: `StmtSequence` abstracts either a single statement or a `CompoundStmt` slice; `saveHash()` recursively hashes statements and all subsequences; `CloneTypeIIStmtDataCollector` gathers structural data; `RecursiveCloneTypeIIHashConstraint` groups by hash; `RecursiveCloneTypeIIVerifyConstraint` removes hash collisions via full structural comparison; `VariablePattern` models variable-use patterns for suspicious-clone refinement.
- Dependencies and integration: uses `StmtVisitor`, `clang/AST/DataCollection.h`, `SourceManager`, `llvm::MD5`, `FoldingSetNodeID`, and clone-constraint interfaces from `CloneDetection.h`.
- Behavioral details: `OnlyLargestCloneConstraint` drops groups contained in larger groups; `FilenamePatternConstraint` filters likely generated files by filename regex; `MinComplexityConstraint` discounts same-macro expansions so macro-generated code does not dominate complexity.
- Risks: subsequence generation in `saveHash()` is combinatorial within large `CompoundStmt`s; `OnlyLargestCloneConstraint` is explicitly quadratic over groups; variable-pattern comparison assumes equal occurrence counts and only reports the first mismatch detail.
- Study notes: the pipeline is hash first, verify second, then optional semantic constraints; the most important correctness boundary is “same collected structural data” rather than textual equality.
