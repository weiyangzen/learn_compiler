# Research: sources/llvm-project/clang/unittests/CodeGen/CMakeLists.txt

Source group: `group-006115-76845136860c`
Grouped report: `Docs/researches/groups/group-006115-76845136860c_research.md`

## `sources/llvm-project/clang/unittests/CodeGen/CMakeLists.txt`
- Purpose: registers `ClangCodeGenTests` in the merged unit-test binary.
- Important configuration: `add_clang_unittest(ClangCodeGenTests ...)` with sources `BufferSourceTest.cpp`, `CodeGenExternalTest.cpp`, `DemangleTrapReasonInDebugInfo.cpp`, `TBAAMetadataTest.cpp`, `CheckTargetFeaturesTest.cpp`; links core AST/Basic/CodeGen/Frontend/Lex/Parse/Serialization libs and LLVM `Core`, `Support`, `TargetParser`.
- Dependencies/integration: uses parent aggregator function rather than distinct target, so these files feed `AllClangUnitTests`.
- Risks/study notes: source list is manual; because this is merged, link and include assumptions must coexist with other unit-test suites.
