# Research: sources/llvm-project/clang/test/ClangScanDeps/header-search-pruning-transitive.c

Source group: `group-005100-ca82a228f4b1`
Grouped report: `Docs/researches/groups/group-005100-ca82a228f4b1_research.md`

## `sources/llvm-project/clang/test/ClangScanDeps/header-search-pruning-transitive.c`
Tests that header-search pruning retains transitive dependency paths to keep module graphs deterministic. Module `X` includes `Y`, and `Y` may or may not find `a.h`; the core check is that two different `Y` hashes imply two different `X` hashes rather than one `X` depending on incompatible `Y` variants.
