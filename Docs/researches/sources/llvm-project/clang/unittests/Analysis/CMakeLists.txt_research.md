# Research: sources/llvm-project/clang/unittests/Analysis/CMakeLists.txt

Source group: `group-006111-cf8e8d12bd4b`
Grouped report: `Docs/researches/groups/group-006111-cf8e8d12bd4b_research.md`

## `sources/llvm-project/clang/unittests/Analysis/CMakeLists.txt`
- Purpose: declares the `ClangAnalysisTests` unit-test target and its library/component dependencies, then includes the `FlowSensitive` subdirectory.
- Important symbols/configuration: `add_clang_unittest(ClangAnalysisTests ...)`, source list, `CLANG_LIBS`, `LINK_LIBS`, and `LLVM_COMPONENTS`.
- Dependencies: links against `clangAST`, `clangASTMatchers`, `clangAnalysis`, `clangTooling`, `clangTesting`, `LLVMTestingSupport`, and `FrontendOpenMP`/`Support`.
- Integration role: build-system entrypoint for the non-flowsensitive analysis tests in this subset.
- Risks: missing library updates when new tests are added can cause link-only failures; the target groups many unrelated tests, so dependency churn affects broad rebuild scope.
- Study notes: use this to see which clang/LLVM libraries analysis tests are expected to consume directly.
