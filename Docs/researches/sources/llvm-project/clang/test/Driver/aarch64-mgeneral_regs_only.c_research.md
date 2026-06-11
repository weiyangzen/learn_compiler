# Research: sources/llvm-project/clang/test/Driver/aarch64-mgeneral_regs_only.c

Source group: `group-005803-e46718fd265c`
Grouped report: `Docs/researches/groups/group-005803-e46718fd265c_research.md`

## `sources/llvm-project/clang/test/Driver/aarch64-mgeneral_regs_only.c`
Purpose: validates `-mgeneral-regs-only` disables floating-point and NEON via `-fp-armv8` and `-neon` target features. Integration is direct cc1 argument inspection. Risk/study: ABI/codegen policy toggle.
