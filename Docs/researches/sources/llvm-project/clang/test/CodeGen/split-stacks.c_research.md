# Research: sources/llvm-project/clang/test/CodeGen/split-stacks.c

Source group: `group-005775-682b8a5fba0b`
Grouped report: `Docs/researches/groups/group-005775-682b8a5fba0b_research.md`

## `sources/llvm-project/clang/test/CodeGen/split-stacks.c`
Purpose: validates `-fsplit-stack` function attribute emission. `foo` and `main` should share an attribute set containing `"split-stack"`, while `nosplit` is exempt via `__attribute__((no_split_stack))`; without the flag, no function gets the attribute. Risk is loss of per-function override or accidental blanket annotation.
