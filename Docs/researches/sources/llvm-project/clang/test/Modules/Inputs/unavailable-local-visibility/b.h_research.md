# Research: sources/llvm-project/clang/test/Modules/Inputs/unavailable-local-visibility/b.h

Source group: `group-005838-576aa98aeaf5`
Grouped report: `Docs/researches/groups/group-005838-576aa98aeaf5_research.md`

## `sources/llvm-project/clang/test/Modules/Inputs/unavailable-local-visibility/b.h`
Purpose: includes `a.h`, asserts `A_H` and `X_H`, and declares `X f();`. Role: verifies local macro/header visibility survives unavailable-module handling. Risk: failures are preprocessor/visibility related.
