# Research: sources/llvm-project/clang/test/Driver/aarch64-gnutools.c

Source group: `group-005803-e46718fd265c`
Grouped report: `Docs/researches/groups/group-005803-e46718fd265c_research.md`

## `sources/llvm-project/clang/test/Driver/aarch64-gnutools.c`
Purpose: ensures a fake GNU toolchain for `aarch64-none-elf` is discovered correctly when using the external assembler. Important behavior is selecting `as` from the provided GCC tree. Risk/study: toolchain path probing only.
