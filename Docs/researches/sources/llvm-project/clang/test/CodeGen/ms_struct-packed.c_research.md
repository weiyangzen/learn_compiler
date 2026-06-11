# Research: sources/llvm-project/clang/test/CodeGen/ms_struct-packed.c

Source group: `group-005771-3f8422d39942`
Grouped report: `Docs/researches/groups/group-005771-3f8422d39942_research.md`

## `sources/llvm-project/clang/test/CodeGen/ms_struct-packed.c`
Purpose: regression for combined `packed` and `ms_struct`. `P1` and `P2` assert that storage units from different base types pack tightly without added alignment padding. Integration role is attribute interaction in layout computation; risk is fallback to ordinary alignment rules.
