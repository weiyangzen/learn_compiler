# Research: sources/llvm-project/clang/test/CodeGenCXX/no-lto-unit.cpp

Source group: `group-005791-4fdc352ebf46`
Grouped report: `Docs/researches/groups/group-005791-4fdc352ebf46_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/no-lto-unit.cpp`
Purpose: checks `-fno-lto-unit` suppresses LTO type metadata even under ThinLTO. Key symbols are class `A` and factory `f()`. Dependencies/integration: bitcode flags and metadata emission. Risks/study notes: assertion is intentionally negative: no `!type` metadata and block analyzer flag `op0=0`.
