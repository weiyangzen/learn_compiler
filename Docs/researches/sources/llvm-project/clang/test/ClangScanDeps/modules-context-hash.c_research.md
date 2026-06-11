# Research: sources/llvm-project/clang/test/ClangScanDeps/modules-context-hash.c

Source group: `group-005100-ca82a228f4b1`
Grouped report: `Docs/researches/groups/group-005100-ca82a228f4b1_research.md`

## `sources/llvm-project/clang/test/ClangScanDeps/modules-context-hash.c`
Core strict-context-hash regression. The same module `mod` is discovered through different include roots (`a` vs `b`) and optional flags; scan output must treat those as distinct module instances with different hashes and file deps, not as one merged dependency.
