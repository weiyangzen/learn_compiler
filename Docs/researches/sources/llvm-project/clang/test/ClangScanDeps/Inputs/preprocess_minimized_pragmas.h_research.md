# Research: sources/llvm-project/clang/test/ClangScanDeps/Inputs/preprocess_minimized_pragmas.h

Source group: `group-005100-ca82a228f4b1`
Grouped report: `Docs/researches/groups/group-005100-ca82a228f4b1_research.md`

## `sources/llvm-project/clang/test/ClangScanDeps/Inputs/preprocess_minimized_pragmas.h`
Preprocessor-fixture header for minimized scanning mode. It exercises `#pragma push_macro/pop_macro`, macro-expanded pragma arguments, conditional includes of `a.h`/`b.h`, and `#pragma include_alias`, so the risk area is missed dependencies when pragma effects are not modeled.
