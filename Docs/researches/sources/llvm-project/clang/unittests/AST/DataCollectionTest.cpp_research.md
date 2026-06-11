# Research: sources/llvm-project/clang/unittests/AST/DataCollectionTest.cpp

Source group: `group-006105-e3ee82c7a4a7`
Grouped report: `Docs/researches/groups/group-006105-e3ee82c7a4a7_research.md`

## `sources/llvm-project/clang/unittests/AST/DataCollectionTest.cpp`
- Purpose: tests statement hashing for the `DataCollection` module by comparing MD5 digests of collected statement data.
- Important symbols: `StmtDataCollector` visitor, generated per-node handlers from `StmtDataCollectors.inc`, callback `StmtHashMatch`, and helpers `hashStmt` / `isStmtHashEqual`.
- Coverage: checks equality/inequality behavior for `DeclRefExpr`, `MemberExpr`, integer/floating/string/bool/character literals, showing which semantic differences should affect hashes.
- Dependencies/integration: relies on `data_collection::addDataToConsumer`, AST matchers, tooling, and generated collector definitions; this supports AST structural comparison workflows.
- Risks/study notes: hash expectations encode semantic identity rules, not textual identity, so some syntactic variants intentionally collide (for example `.10` vs `.1`, or `X.x` vs `(&X)->x`).
