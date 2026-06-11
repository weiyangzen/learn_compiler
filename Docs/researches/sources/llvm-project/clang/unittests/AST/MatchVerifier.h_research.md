# Research: sources/llvm-project/clang/unittests/AST/MatchVerifier.h

Source group: `group-006106-8eb2ac0a0f3c`
Grouped report: `Docs/researches/groups/group-006106-8eb2ac0a0f3c_research.md`

## `sources/llvm-project/clang/unittests/AST/MatchVerifier.h`
- Purpose: reusable unit-test harness for AST matcher assertions, especially source location/range, dump, and print verification.
- Important symbols: templated `MatchVerifier<NodeType>` implements `MatchFinder::MatchCallback`; `LocationVerifier`, `RangeVerifier`, `DumpVerifier`, and `PrintVerifier` layer concrete checks on top; there is a `DynTypedNode` specialization for bound-node access.
- Dependencies/config: integrates AST matchers, `tooling::runToolOnCodeWithArgs`, `clang/Testing/CommandLineArgs.h`, and `TestLanguage.def` for automatic language/file selection.
- Integration/risk/study notes: this is shared test infrastructure for files like `SourceLocationTest.cpp`; it is stateful (`Verified`, `VerifyResult`) and only checks the bound node with id `""`, so misuse in multi-match scenarios would be easy.
