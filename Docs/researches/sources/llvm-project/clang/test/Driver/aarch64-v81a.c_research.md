# Research: sources/llvm-project/clang/test/Driver/aarch64-v81a.c

Source group: `group-005804-93a01b56ec26`
Grouped report: `Docs/researches/groups/group-005804-93a01b56ec26_research.md`

## `sources/llvm-project/clang/test/Driver/aarch64-v81a.c`
Purpose: validates `-march=armv8.1a` and `armv8.1-a` parsing for AArch64, including endianness normalization. Key checks assert `-target-cpu generic`, feature `+v8.1a`, and default `+neon` for both `aarch64` and `aarch64_be`, plus `arm64` alias coverage. Integration role: locks down architecture-string parsing and triple rewriting; risk is feature default drift, especially if baseline NEON assumptions or triple text change.
