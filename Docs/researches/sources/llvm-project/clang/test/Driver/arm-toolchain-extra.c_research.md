# Research: sources/llvm-project/clang/test/Driver/arm-toolchain-extra.c

Source group: `group-005805-ac50b339b52f`
Grouped report: `Docs/researches/groups/group-005805-ac50b339b52f_research.md`

## `sources/llvm-project/clang/test/Driver/arm-toolchain-extra.c`
Purpose: tests bare-metal ARM toolchain discovery when no GCC install is detected, using symlinked trees to find linker, headers, startup objects, and runtime libraries relative to the driver location or sysroot. Dependencies include shell ops, `%S/Inputs/basic_arm_nogcc_tree`, and `-no-canonical-prefixes`; study note: this covers fallback path heuristics, so path normalization changes are risky.
