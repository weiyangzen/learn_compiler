# Research: sources/llvm-project/clang/test/Index/targeted-preamble.h

Source group: `group-005832-0e8a67dcc5e5`
Grouped report: `Docs/researches/groups/group-005832-0e8a67dcc5e5_research.md`

## `sources/llvm-project/clang/test/Index/targeted-preamble.h`
Purpose: minimal header contributing `extern int PreambleVar;`. Integration role: included directly by the main targeted test files so editing-mode preamble handling can be distinguished from PCH-deserialized declarations. Study note: the symbol exists mainly to detect accidental preamble deserialization.
