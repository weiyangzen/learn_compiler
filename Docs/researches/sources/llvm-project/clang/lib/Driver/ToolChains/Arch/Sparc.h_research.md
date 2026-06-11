# Research: sources/llvm-project/clang/lib/Driver/ToolChains/Arch/Sparc.h

Source group: `group-004901-6282e01edf34`
Grouped report: `Docs/researches/groups/group-004901-6282e01edf34_research.md`

## `sources/llvm-project/clang/lib/Driver/ToolChains/Arch/Sparc.h`
Purpose: exposes the SPARC helper API and local `FloatABI` enum. Important API: float ABI, target CPU, target features, and assembler mode lookup. Study note: like other arch headers here, it isolates toolchain code from SPARC-specific option semantics.
