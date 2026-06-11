# Research: sources/llvm-project/clang/test/CodeGen/distributed-thin-lto/cs-irpgo.c

Source group: `group-005766-8fbf96395fc4`
Grouped report: `Docs/researches/groups/group-005766-8fbf96395fc4_research.md`

## `sources/llvm-project/clang/test/CodeGen/distributed-thin-lto/cs-irpgo.c`
Purpose: end-to-end driver test for distributed ThinLTO with context-sensitive PGO generation. Only `main` exists; study note is the value is in the RUN pipeline (`clang`, `llvm-lto2`, `-fthinlto-index`), not source complexity.
