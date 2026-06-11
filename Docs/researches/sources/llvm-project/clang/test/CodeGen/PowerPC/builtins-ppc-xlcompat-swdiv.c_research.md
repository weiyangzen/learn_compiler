# Research: sources/llvm-project/clang/test/CodeGen/PowerPC/builtins-ppc-xlcompat-swdiv.c

Source group: `group-005173-5b0fd9b8c53e`
Grouped report: `Docs/researches/groups/group-005173-5b0fd9b8c53e_research.md`

## `sources/llvm-project/clang/test/CodeGen/PowerPC/builtins-ppc-xlcompat-swdiv.c`
- Purpose: verifies software-division helper builtins lower to ordinary floating division and inherit fast-math flags when enabled.
- Important symbols: `__swdiv`, `__swdivs`, `__builtin_ppc_swdiv`, `__builtin_ppc_swdivs`.
- Dependencies/config: normal runs plus `-ffast-math -ffp-contract=fast` `CHECK-OFAST`.
- Integration role: shows these helpers are frontend aliases, not special PPC intrinsics.
- Risks/study notes: the only semantic distinction checked is whether `fdiv` gets the `fast` flag under aggressive FP options.
