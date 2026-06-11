# Research: sources/llvm-project/clang/test/Driver/aarch64-cortex-a57.c

Source group: `group-005803-e46718fd265c`
Grouped report: `Docs/researches/groups/group-005803-e46718fd265c_research.md`

## `sources/llvm-project/clang/test/Driver/aarch64-cortex-a57.c`
Purpose: CPU/tune mapping test for `cortex-a57`, including precedence when both `-mcpu` and `-mtune` are present. Important check: `-mcpu` wins regardless of ordering. Risk/study: documents option precedence as well as CPU recognition.
