# Research: sources/llvm-project/clang/unittests/StaticAnalyzer/ConflictingEvalCallsTest.cpp

Source group: `group-006127-8ae6a91d0c22`
Grouped report: `Docs/researches/groups/group-006127-8ae6a91d0c22_research.md`

## `sources/llvm-project/clang/unittests/StaticAnalyzer/ConflictingEvalCallsTest.cpp`
- Purpose: ensures debug builds detect multiple `eval::Call` checkers trying to evaluate the same call.
- Important symbols: shared `EvalCallBase`, two derived checkers `EvalCallFoo1/Foo2`, `addEvalFooCheckers`, and the `ASSERT_DEATH` regex.
- Dependencies/integration: uses the checker-registration harness and analyzer debug assertions.
- Risks/study notes: gated out under `NDEBUG`; this documents a checker API exclusivity rule rather than runtime user-facing behavior.
