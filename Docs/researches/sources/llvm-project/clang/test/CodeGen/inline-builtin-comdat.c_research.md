# Research: sources/llvm-project/clang/test/CodeGen/inline-builtin-comdat.c

Source group: `group-005768-7765d6e6a3cd`
Grouped report: `Docs/researches/groups/group-005768-7765d6e6a3cd_research.md`

## `sources/llvm-project/clang/test/CodeGen/inline-builtin-comdat.c`
Purpose: ensures inline builtins are not emitted using `.inline` helpers when linkage is ODR-like on Windows. `frexpl` is an always-inline wrapper around `frexp`, and the test asserts the `.inline` helper name never appears. Dependency is x86_64-windows IR emission with LLVM passes disabled. Integration role: protects comdat/linkage handling for inline builtins under MS ABI. Risk: emitting helper clones for odr linkage would create duplicate or malformed symbols.
