# Research: sources/llvm-project/clang/test/CodeGen/mips-count-builtins.c

Source group: `group-005770-f56b703faac1`
Grouped report: `Docs/researches/groups/group-005770-f56b703faac1_research.md`

## `sources/llvm-project/clang/test/CodeGen/mips-count-builtins.c`
Purpose: ensures MIPS count-leading/trailing-zero builtins lower with “zero is defined” semantics. Key symbols/config: `__builtin_clzs`, `__builtin_ctzs`, `__builtin_clz`, `__builtin_ctz`, `__builtin_clzll`, `__builtin_ctzll`, and LLVM `ctlz/cttz` calls with `i1 false`; integration role is builtin semantic-lowering coverage; study note is the second intrinsic operand is the key contract here.
