# Research: sources/llvm-project/clang/test/Driver/x86-mtune.c

Source group: `group-005820-c027e19d7699`
Grouped report: `Docs/researches/groups/group-005820-c027e19d7699_research.md`

## `sources/llvm-project/clang/test/Driver/x86-mtune.c`
Acceptance/precedence test for `-mtune=` on x86_64, including separation from `-march=` and rejection of `x86-64-vN` tuning names. Integration role is tuning-CPU selection without changing ABI-visible `-target-cpu`.
