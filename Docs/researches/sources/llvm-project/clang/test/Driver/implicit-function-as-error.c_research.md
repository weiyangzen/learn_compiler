# Research: sources/llvm-project/clang/test/Driver/implicit-function-as-error.c

Source group: `group-005811-928a22654cff`
Grouped report: `Docs/researches/groups/group-005811-928a22654cff_research.md`

## `sources/llvm-project/clang/test/Driver/implicit-function-as-error.c`
Purpose: verifies 64-bit iOS/watchOS configurations promote implicit function declarations to errors. The body intentionally calls undeclared `printf` and `radar_10894044_not_declared`, using `-Xclang -verify` expected diagnostics; integration role is platform-default diagnostic policy. Study note: the source is minimal because the signal is entirely in target/arch/min-version selection.
