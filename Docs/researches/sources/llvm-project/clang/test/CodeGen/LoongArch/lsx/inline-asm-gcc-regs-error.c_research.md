# Research: sources/llvm-project/clang/test/CodeGen/LoongArch/lsx/inline-asm-gcc-regs-error.c

Source group: `group-005169-5f6076d474d1`
Grouped report: `Docs/researches/groups/group-005169-5f6076d474d1_research.md`

## `sources/llvm-project/clang/test/CodeGen/LoongArch/lsx/inline-asm-gcc-regs-error.c`
Purpose: negative LoongArch LSX inline-asm parsing test that rejects invalid explicit register variables; important symbols/config are `v16i8`, `register ... asm("vr0")`, `register ... asm("$vr32")`, and `-triple loongarch64`; integration role is pinning Clang’s accepted LSX register-name set and diagnostic text before IR emission; risk/study note: coverage is intentionally narrow and only exercises two invalid spellings, with valid boundary cases split into companion tests.
