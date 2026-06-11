# Research: sources/llvm-project/clang/test/CIR/CodeGen/empty-union.c

Source group: `group-005057-d156c4a26775`
Grouped report: `Docs/researches/groups/group-005057-d156c4a26775_research.md`

## `sources/llvm-project/clang/test/CIR/CodeGen/empty-union.c`
C-mode empty union layout test. CIR models `union Empty {}` and aligned variants as zero-member records with no padding, while allocas still carry ABI alignment; the risk is keeping C behavior distinct from the padded C++ model.
