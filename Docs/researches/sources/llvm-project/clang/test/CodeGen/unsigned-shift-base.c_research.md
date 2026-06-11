# Research: sources/llvm-project/clang/test/CodeGen/unsigned-shift-base.c

Source group: `group-005776-1bf0a72588ea`
Grouped report: `Docs/researches/groups/group-005776-1bf0a72588ea_research.md`

## `sources/llvm-project/clang/test/CodeGen/unsigned-shift-base.c`
Purpose: checks `unsigned-shift-base` instrumentation for left shifts of unsigned values. `lsh_overflow` shows exponent-range checking, shifted-out-bit analysis, and a single handler path; risk is accidentally reusing signed-shift overflow logic.
