# Research: sources/llvm-project/clang/unittests/StaticAnalyzer/IsCLibraryFunctionTest.cpp

Source group: `group-006127-8ae6a91d0c22`
Grouped report: `Docs/researches/groups/group-006127-8ae6a91d0c22_research.md`

## `sources/llvm-project/clang/unittests/StaticAnalyzer/IsCLibraryFunctionTest.cpp`
- Purpose: checks `CheckerContext::isCLibraryFunction` classification heuristics.
- Important symbols: `IsCLibraryFunctionTest` fixture, AST matcher retrieval of the single `FunctionDecl`, and cases covering global, `extern "C"`, static, anonymous namespace, `std`, other namespaces, and class members.
- Dependencies/integration: simple AST-based test of static-analyzer helper logic.
- Risks/study notes: behavior is namespace/linkage-policy based, not signature based; `std` is treated specially as eligible C-library surface.
