# Research: sources/llvm-project/clang/test/CodeGen/PowerPC/builtins-ppc-xlcompat-LoadReseve-StoreCond.c

Source group: `group-005173-5b0fd9b8c53e`
Grouped report: `Docs/researches/groups/group-005173-5b0fd9b8c53e_research.md`

## `sources/llvm-project/clang/test/CodeGen/PowerPC/builtins-ppc-xlcompat-LoadReseve-StoreCond.c`
- Purpose: verifies non-64-bit-exclusive reservation/store-conditional XL-compatible builtins, especially POWER8-only byte/halfword forms.
- Important symbols: `test_lwarx`, `test_lharx`, `test_lbarx`, `test_stwcx`, `test_sthcx`, plus `*_intret` regression cases where smaller loads are returned as `int`.
- Dependencies/config: normal runs use `-target-cpu pwr8`; commented `RAUN` lines clearly intend negative checks for `pwr7` feature rejection on `lharx/lbarx/sthcx`.
- Integration role: ensures smaller-width reservation builtins lower correctly and that implicit return promotion does not break codegen.
- Risks/study notes: the typoed `RAUN` means the negative run lines are not active as shown here; the source still documents intended feature gating and past return-type issues.
