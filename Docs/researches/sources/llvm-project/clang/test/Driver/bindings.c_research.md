# Research: sources/llvm-project/clang/test/Driver/bindings.c

Source group: `group-005806-0820ce15b869`
Grouped report: `Docs/researches/groups/group-005806-0820ce15b869_research.md`

## `sources/llvm-project/clang/test/Driver/bindings.c`
- Purpose: exercises `-ccc-print-bindings` job graph reporting.
- Key coverage: basic compile/assemble/link chain, syntax-only short-circuit, Darwin tool bindings, and GNU/Darwin static library tool selection.
- Dependencies/integration: driver action graph only; it checks tool-class names like `GNU::Assembler`, `darwin::Linker`, `GNU::StaticLibTool`.
- Risks/study notes: structural test rather than flag test; tool name or pipeline refactors will break it even if behavior stays equivalent.
