# Research: sources/llvm-project/clang/test/CodeGen/AArch64/arguments-hfa-v3.c

Source group: `group-005102-ffaacd1f28dd`
Grouped report: `Docs/researches/groups/group-005102-ffaacd1f28dd_research.md`

## `sources/llvm-project/clang/test/CodeGen/AArch64/arguments-hfa-v3.c`
Purpose: checks Darwin AArch64 handling of HFA-like aggregates built from 3-lane vectors, including mixed aggregate cases. Important symbols are `HFAv3`, `MixedHFAv3`, `test`, `test_mixed`; risk is unusual vector-type coercion.
