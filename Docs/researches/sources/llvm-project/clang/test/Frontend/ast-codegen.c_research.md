# Research: sources/llvm-project/clang/test/Frontend/ast-codegen.c

Source group: `group-005822-cf9227a9e93f`
Grouped report: `Docs/researches/groups/group-005822-cf9227a9e93f_research.md`

## `sources/llvm-project/clang/test/Frontend/ast-codegen.c`
Purpose: ensures `.ast` output can round-trip into LLVM IR preserving asm, globals, and functions. Symbols/config: `__asm__("foo")`, `g0`, `f0`. Deps/integration: AST serialization/deserialization and codegen. Risks/study: AST files are ABI-like compiler artifacts; round-trip fidelity matters.
