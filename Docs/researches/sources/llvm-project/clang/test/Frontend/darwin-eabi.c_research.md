# Research: sources/llvm-project/clang/test/Frontend/darwin-eabi.c

Source group: `group-005822-cf9227a9e93f`
Grouped report: `Docs/researches/groups/group-005822-cf9227a9e93f_research.md`

## `sources/llvm-project/clang/test/Frontend/darwin-eabi.c`
Purpose: verifies Darwin bare-metal ARM triples do not define hosted OS version macros. Symbols/config: multiple arm/thumb Apple triples, `CHECK-NOT` for iPhone/macOS version macros. Deps/integration: target macro predefinition. Risks/study: target-env classification influences many downstream conditionals.
