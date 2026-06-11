# Research: sources/llvm-project/clang/test/Parser/cxx-alias-decl-split-angle-fixit.cpp

Source group: `group-006019-712e0a0755ad`
Grouped report: `Docs/researches/groups/group-006019-712e0a0755ad_research.md`

## `sources/llvm-project/clang/test/Parser/cxx-alias-decl-split-angle-fixit.cpp`
Purpose: fix-it regression for a malformed alias declaration `using A = X<int>>;`. The parser should diagnose missing `;` rather than mis-handle the extra `>`, and the parseable fix-it must insert `;` at the correct spot. Integration role is precise recovery in alias declarations with split angle tokens.
