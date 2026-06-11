# Research: sources/llvm-project/clang/test/Driver/loongarch-munaligned-access.c

Source group: `group-005812-93a5a337b132`
Grouped report: `Docs/researches/groups/group-005812-93a5a337b132_research.md`

## `sources/llvm-project/clang/test/Driver/loongarch-munaligned-access.c`
Purpose: covers LoongArch alignment policy flags, mapping `-mstrict-align`/`-mno-strict-align` to `-target-feature -ual/+ual`, plus rejection of unsupported `-munaligned-access` spellings. Integration role: preserves the target-specific public interface while documenting that generic unaligned-access spellings are not accepted. Risk: dual naming (`strict-align` vs `unaligned-access`) is a common source of regressions.
