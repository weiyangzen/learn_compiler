# Research: sources/llvm-project/clang/test/ClangScanDeps/modules-incomplete-umbrella.c

Source group: `group-005101-b4af24102200`
Grouped report: `Docs/researches/groups/group-005101-b4af24102200_research.md`

## `sources/llvm-project/clang/test/ClangScanDeps/modules-incomplete-umbrella.c`
Two-part regression for incomplete framework umbrellas: first, a TU textually includes `FW/Two.h`; second, a regular module `Mod` includes the same framework headers. The scan must report both explicitly imported module `FW` and non-imported-but-loaded private module `FW_Private`, keep their `link-libraries`/`file-deps`, and generate rsp-compatible outputs; this is a good study case for module discovery beyond direct `@import`.
