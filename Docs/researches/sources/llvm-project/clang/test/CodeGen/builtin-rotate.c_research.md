# Research: sources/llvm-project/clang/test/CodeGen/builtin-rotate.c

Source group: `group-005755-5755130cbe7c`
Grouped report: `Docs/researches/groups/group-005755-5755130cbe7c_research.md`

## `sources/llvm-project/clang/test/CodeGen/builtin-rotate.c`
Comprehensive rotate-builtin lowering test for legacy typed builtins, C2Y `__builtin_stdc_rotate_{left,right}`, `_BitInt`, optional `__int128`, and `<stdbit.h>` typed spellings. It pins mapping to `llvm.fshl/fshr`, especially modulo handling of negative or oversized counts and arbitrary-width integers; risk is semantic drift around count normalization and non-power-of-two bit widths.
