# Research: sources/llvm-project/clang/test/Modules/Inputs/StdDef/ptrdiff_t.h

Source group: `group-005837-b2d8e800bf38`
Grouped report: `Docs/researches/groups/group-005837-b2d8e800bf38_research.md`

## `sources/llvm-project/clang/test/Modules/Inputs/StdDef/ptrdiff_t.h`
Defines `__need_ptrdiff_t` then includes `<stddef.h>`; tests partial stddef needs-handling. Risk/study: macro contract with stddef module.
