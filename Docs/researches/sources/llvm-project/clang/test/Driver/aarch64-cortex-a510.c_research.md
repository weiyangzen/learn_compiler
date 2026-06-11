# Research: sources/llvm-project/clang/test/Driver/aarch64-cortex-a510.c

Source group: `group-005803-e46718fd265c`
Grouped report: `Docs/researches/groups/group-005803-e46718fd265c_research.md`

## `sources/llvm-project/clang/test/Driver/aarch64-cortex-a510.c`
Purpose: verifies `cortex-a510` defaults do not imply crypto subfeatures, while `+crypto` enables `aes`, `sha2`, `sha3`, and `sm4`. Integration is `-mcpu` parsing with extension suffixes. Risk/study: captures nuanced subfeature policy on modern Arm cores.
