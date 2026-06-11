# Research: sources/llvm-project/clang/test/Driver/arm-aarch64-multilib-invalid-arch.c

Source group: `group-005804-93a01b56ec26`
Grouped report: `Docs/researches/groups/group-005804-93a01b56ec26_research.md`

## `sources/llvm-project/clang/test/Driver/arm-aarch64-multilib-invalid-arch.c`
Purpose: negative sanity test that invalid `-march` is rejected under multilib selection for both `arm-none-eabi` and `aarch64-none-elf`. Integration role: ensures multilib processing does not mask ordinary architecture validation. Risk is minimal.
