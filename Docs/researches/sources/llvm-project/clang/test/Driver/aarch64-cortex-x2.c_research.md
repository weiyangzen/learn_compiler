# Research: sources/llvm-project/clang/test/Driver/aarch64-cortex-x2.c

Source group: `group-005803-e46718fd265c`
Grouped report: `Docs/researches/groups/group-005803-e46718fd265c_research.md`

## `sources/llvm-project/clang/test/Driver/aarch64-cortex-x2.c`
Purpose: high-end core test ensuring `cortex-x2` defaults do not enable crypto subfeatures but `+crypto` does. Important target features checked are `aes`, `sha2`, `sha3`, `sm4`. Risk/study: same policy space as A510/A710.
