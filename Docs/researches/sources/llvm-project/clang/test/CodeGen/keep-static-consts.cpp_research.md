# Research: sources/llvm-project/clang/test/CodeGen/keep-static-consts.cpp

Source group: `group-005768-7765d6e6a3cd`
Grouped report: `Docs/researches/groups/group-005768-7765d6e6a3cd_research.md`

## `sources/llvm-project/clang/test/CodeGen/keep-static-consts.cpp`
Purpose: verifies `-fkeep-static-consts` retains internal constants and places them in `llvm.compiler.used`. Key symbols are `srcvers`, `srcvers2`, `N`, and externally visible `b`. Dependency is C++ IR emission on x86_64 Linux. Integration role: prevents constant folding/elision from dropping user-requested symbols. Risk is straightforward retention policy.
