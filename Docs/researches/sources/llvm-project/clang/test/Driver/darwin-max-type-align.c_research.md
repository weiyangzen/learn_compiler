# Research: sources/llvm-project/clang/test/Driver/darwin-max-type-align.c

Source group: `group-005808-5c9bf688d676`
Grouped report: `Docs/researches/groups/group-005808-5c9bf688d676_research.md`

## `sources/llvm-project/clang/test/Driver/darwin-max-type-align.c`
Purpose: tests Darwin default `-fmax-type-align=16`, explicit override, and disabling with `-fno-max-type-align`. Role: frontend flag default/override contract. Risk: target default changes would ripple into ABI-sensitive alignment behavior.
