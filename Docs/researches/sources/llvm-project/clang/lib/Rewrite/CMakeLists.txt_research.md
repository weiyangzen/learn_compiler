# Research: sources/llvm-project/clang/lib/Rewrite/CMakeLists.txt

Source group: `group-004958-997bc262123f`
Grouped report: `Docs/researches/groups/group-004958-997bc262123f_research.md`

## `sources/llvm-project/clang/lib/Rewrite/CMakeLists.txt`
- Purpose: builds `clangRewrite` from `HTMLRewrite.cpp`, `Rewriter.cpp`, and `TokenRewriter.cpp`.
- Important config: links LLVM `Support` component plus `clangBasic` and `clangLex`; no extra generated sources or optional deps are declared here.
- Integration/risk: establishes the rewrite library boundary; if a source gains new AST/Sema dependencies, this file may need corresponding `LINK_LIBS` updates.
