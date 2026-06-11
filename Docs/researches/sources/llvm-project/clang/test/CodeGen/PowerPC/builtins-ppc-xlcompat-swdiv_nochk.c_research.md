# Research: sources/llvm-project/clang/test/CodeGen/PowerPC/builtins-ppc-xlcompat-swdiv_nochk.c

Source group: `group-005173-5b0fd9b8c53e`
Grouped report: `Docs/researches/groups/group-005173-5b0fd9b8c53e_research.md`

## `sources/llvm-project/clang/test/CodeGen/PowerPC/builtins-ppc-xlcompat-swdiv_nochk.c`
- Purpose: tests “nochk” division helpers, which always lower to `fdiv fast`.
- Important symbols: `__swdiv_nochk`, `__swdivs_nochk` and builtin-spelling equivalents; extra functions add a subsequent `fadd` to verify fast flags do not automatically propagate to later ops in checked IR.
- Dependencies/config: 64-bit Linux and AIX.
- Integration role: documents the contract difference from plain `swdiv`: these builtins force unchecked/fast division semantics at the call site.
- Risks/study notes: important if debugging FP-mode behavior, because the file proves the fast flag is attached on the division itself even without global fast-math options.
