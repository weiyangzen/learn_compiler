# Research: sources/llvm-project/clang/tools/libclang/Rewrite.cpp

Source group: `group-006102-cbdfef6f0c7f`
Grouped report: `Docs/researches/groups/group-006102-cbdfef6f0c7f_research.md`

## `sources/llvm-project/clang/tools/libclang/Rewrite.cpp`
- Purpose: implements the libclang rewriter C API on top of `clang::Rewriter`.
- Important symbols/config: `clang_CXRewriter_create` validates TU and constructs `Rewriter` from the TU source manager/lang opts; edit operations translate `CXSourceLocation`/`CXSourceRange` back to Clang source constructs via `cxloc`.
- Dependencies/integration/risk: depends on `CXSourceLocation`, `CXTranslationUnit`, and `Rewrite/Core/Rewriter`; exported via `libclang.map`. Risk is that rewrite correctness depends on source-range semantics defined in `CXSourceLocation.h`, especially half-open range translation.
