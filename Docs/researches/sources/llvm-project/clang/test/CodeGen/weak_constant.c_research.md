# Research: sources/llvm-project/clang/test/CodeGen/weak_constant.c

Source group: `group-005777-dde1bc09357f`
Grouped report: `Docs/researches/groups/group-005777-dde1bc09357f_research.md`

## `sources/llvm-project/clang/test/CodeGen/weak_constant.c`
Interposability test distinguishing `weak` from `selectany` constants under optimization. `x` must remain load-based while `y` can be constant-folded; integration role is linkage-driven IPO/constant-propagation behavior, and the risk is optimizer changes that blur the intended distinction.
