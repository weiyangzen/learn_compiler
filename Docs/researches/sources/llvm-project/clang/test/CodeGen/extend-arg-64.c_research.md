# Research: sources/llvm-project/clang/test/CodeGen/extend-arg-64.c

Source group: `group-005766-8fbf96395fc4`
Grouped report: `Docs/researches/groups/group-005766-8fbf96395fc4_research.md`

## `sources/llvm-project/clang/test/CodeGen/extend-arg-64.c`
Purpose: tests `-fextend-arguments=64` on supported targets for varargs and K&R-style calls. Symbols `vararg`, `knr`, globals of many integer/FP widths, and `test`; integration role is ABI argument promotion, with risk in sign/zero extension policy and unsupported-target no-op behavior.
