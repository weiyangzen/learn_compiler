# Research: sources/llvm-project/clang/test/CodeGen/lifetime2.c

Source group: `group-005768-7765d6e6a3cd`
Grouped report: `Docs/researches/groups/group-005768-7765d6e6a3cd_research.md`

## `sources/llvm-project/clang/test/CodeGen/lifetime2.c`
Purpose: exercises when lifetime markers are omitted because gotos, switches, computed gotos, or backward jumps can bypass declarations. Functions include `foo`, `no_goto_bypass`, `goto_bypass`, `no_switch_bypass`, `switch_bypass`, `indirect_jump`, and `jump_backward_over_declaration`. Dependencies are `-O2`, optional `-disable-lifetime-markers`, and precise CFG-sensitive lifetime analysis. Integration role: protects conservative marker placement to avoid incorrect lifetime end/start around re-entered scopes. Risk/study note: this file is mostly about bypass analysis, not simple stack allocation.
