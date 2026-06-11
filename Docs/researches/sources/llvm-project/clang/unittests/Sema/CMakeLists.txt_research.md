# Research: sources/llvm-project/clang/unittests/Sema/CMakeLists.txt

Source group: `group-006127-8ae6a91d0c22`
Grouped report: `Docs/researches/groups/group-006127-8ae6a91d0c22_research.md`

## `sources/llvm-project/clang/unittests/Sema/CMakeLists.txt`
- Purpose: defines the standalone `SemaTests` unit-test target for faster incremental builds.
- Important configuration: `add_distinct_clang_unittest(SemaTests ...)` with source list, `CLANG_LIBS` (`clangAST`, `clangSema`, `clangTooling`, etc.), link libs (`LLVMTestingAnnotations`, `LLVMTestingSupport`, `clangTesting`), and LLVM components (`FrontendOpenMP`, `Support`).
- Dependencies/integration: build-level declaration that keeps Sema tests separate from `AllClangTests`; comments explain the binary-size/build-speed tradeoff.
- Risks/study notes: target membership is the practical manifest for what Sema behavior is being regression-tested here.
