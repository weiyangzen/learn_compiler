# Research: sources/llvm-project/clang/test/PCH/pch-input-path-independent.c

Source group: `group-006019-712e0a0755ad`
Grouped report: `Docs/researches/groups/group-006019-712e0a0755ad_research.md`

## `sources/llvm-project/clang/test/PCH/pch-input-path-independent.c`
Purpose: verifies deterministic chained-PCH output regardless of whether the parent PCH path is passed as absolute, relative, or from a different working directory. The split-file inputs are trivial (`h1.h` and `bridging.h`), and `diff` on the resulting PCHs is the real assertion. Risk is embedding noncanonical input paths into serialized state.
