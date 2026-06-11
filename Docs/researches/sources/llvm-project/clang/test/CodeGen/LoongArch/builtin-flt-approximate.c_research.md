# Research: sources/llvm-project/clang/test/CodeGen/LoongArch/builtin-flt-approximate.c

Source group: `group-005164-ecc560b816fc`
Grouped report: `Docs/researches/groups/group-005164-ecc560b816fc_research.md`

## `sources/llvm-project/clang/test/CodeGen/LoongArch/builtin-flt-approximate.c`
- Purpose: float version of the approximate builtin lowering test.
- Important symbols/integration: `frecipe_s`, `frsqrte_s`, alias spellings, and `llvm.loongarch.frecipe.s` / `frsqrte.s`. Risk/study note: same plumbing as the double file, but for `+f` paths.
