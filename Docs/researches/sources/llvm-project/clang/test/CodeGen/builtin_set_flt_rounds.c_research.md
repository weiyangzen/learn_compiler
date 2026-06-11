# Research: sources/llvm-project/clang/test/CodeGen/builtin_set_flt_rounds.c

Source group: `group-005755-5755130cbe7c`
Grouped report: `Docs/researches/groups/group-005755-5755130cbe7c_research.md`

## `sources/llvm-project/clang/test/CodeGen/builtin_set_flt_rounds.c`
Cross-target smoke test for `__builtin_set_flt_rounds`. Its only requirement is correct lowering to `llvm.set.rounding(i32 1)`, so it covers frontend exposure of runtime rounding-mode control.
