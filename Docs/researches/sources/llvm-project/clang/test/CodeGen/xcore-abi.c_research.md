# Research: sources/llvm-project/clang/test/CodeGen/xcore-abi.c

Source group: `group-005777-dde1bc09357f`
Grouped report: `Docs/researches/groups/group-005777-dde1bc09357f_research.md`

## `sources/llvm-project/clang/test/CodeGen/xcore-abi.c`
XCore-specific ABI and builtin regression: verifies type sizes/alignments, constant section placement, varargs lowering for scalars/aggregates/arrays, several `__builtin_xcore_*` intrinsics, and character signedness. Important dependencies are target registration, `<stdarg.h>`, and section `.cp.rodata`; integration role is target ABI + builtin mapping, with especially useful study notes in the vararg cases for nonstandard aggregate passing.
