# Research: sources/llvm-project/clang/test/CodeGen/tune-cpu.c

Source group: `group-005776-1bf0a72588ea`
Grouped report: `Docs/researches/groups/group-005776-1bf0a72588ea_research.md`

## `sources/llvm-project/clang/test/CodeGen/tune-cpu.c`
Purpose: ensures `-tune-cpu` is preserved as an LLVM function attribute distinct from `target-cpu`. `baz` is a stub; the risk is backend tuning hints being dropped before attribute emission.
