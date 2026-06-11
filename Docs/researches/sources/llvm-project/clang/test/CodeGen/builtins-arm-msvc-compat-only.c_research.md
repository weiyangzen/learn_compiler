# Research: sources/llvm-project/clang/test/CodeGen/builtins-arm-msvc-compat-only.c

Source group: `group-005755-5755130cbe7c`
Grouped report: `Docs/researches/groups/group-005755-5755130cbe7c_research.md`

## `sources/llvm-project/clang/test/CodeGen/builtins-arm-msvc-compat-only.c`
Positive/negative pair for `__emit`: accepted on Thumb Windows MSVC mode, rejected as undeclared on plain EABI. The emitted IR is inline asm `.inst.n`, and the truncated constant case documents that only the low 16 bits are used.
