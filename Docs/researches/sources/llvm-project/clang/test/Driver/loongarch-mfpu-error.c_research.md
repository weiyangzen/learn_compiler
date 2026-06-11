# Research: sources/llvm-project/clang/test/Driver/loongarch-mfpu-error.c

Source group: `group-005812-93a5a337b132`
Grouped report: `Docs/researches/groups/group-005812-93a5a337b132_research.md`

## `sources/llvm-project/clang/test/Driver/loongarch-mfpu-error.c`
Purpose: negative test for `-mfpu=` value validation on LoongArch. It checks the accepted domain exactly: `64`, `32`, `none`, and `0` as an alias for `none`. Integration role: prevents silent acceptance of unsupported FPU spellings. Risk: diagnostic text is brittle by design.
