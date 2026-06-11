# Research: sources/llvm-project/clang/unittests/Tooling/Syntax/CMakeLists.txt

Source group: `group-006131-f20586dca297`
Grouped report: `Docs/researches/groups/group-006131-f20586dca297_research.md`

## `sources/llvm-project/clang/unittests/Tooling/Syntax/CMakeLists.txt`
- Purpose: defines the `SyntaxTests` unittest target.
- Important configuration: `add_clang_unittest(SyntaxTests ...)` includes `TreeTestBase.cpp`, `BuildTreeTest.cpp`, `MutationsTest.cpp`, `SynthesisTest.cpp`, `TreeTest.cpp`, and `TokensTest.cpp`.
- Dependencies: links against `clangAST`, `clangBasic`, `clangFrontend`, `clangLex`, `clangSerialization`, `clangTooling`, `clangToolingCore`, `clangToolingSyntax`, plus test libs `clangTesting`, `LLVMTestingAnnotations`, and `LLVMTestingSupport`; requires LLVM `Support`.
- Integration role: this target groups syntax-tree, token-buffer, synthesis, and mutation tests into one unit-test binary.
- Risks/study notes: link dependencies show the test surface crosses parsing, lexing, serialization, tooling, and syntax subsystems; adding new test helpers here can silently broaden binary linkage and test startup cost.
