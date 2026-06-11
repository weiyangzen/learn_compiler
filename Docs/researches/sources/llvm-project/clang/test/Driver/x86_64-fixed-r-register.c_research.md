# Research: sources/llvm-project/clang/test/Driver/x86_64-fixed-r-register.c

Source group: `group-005820-c027e19d7699`
Grouped report: `Docs/researches/groups/group-005820-c027e19d7699_research.md`

## `sources/llvm-project/clang/test/Driver/x86_64-fixed-r-register.c`
Extends fixed-register reservation to x86_64 GPRs `r8`-`r15` and APX `r16`-`r31` when `egpr` is enabled. Key risk is APX gating: high registers must error without `-mapx-features=egpr`. This is ABI-relevant because fixed registers affect calling convention availability and allocator constraints.
