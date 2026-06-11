# Research: sources/llvm-project/clang/test/CodeGen/builtin_float.c

Source group: `group-005755-5755130cbe7c`
Grouped report: `Docs/researches/groups/group-005755-5755130cbe7c_research.md`

## `sources/llvm-project/clang/test/CodeGen/builtin_float.c`
Floating builtin comparison test on Windows and big-endian PPC, with special handling for `__fp16`. It ensures `__builtin_is*` comparisons preserve operand precision instead of variadic-promoting everything, and that `__builtin_isinf` uses either native `f16` classification or an `f32`-promoted fallback depending on target support.
