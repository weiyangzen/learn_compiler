# Research: sources/llvm-project/clang/test/CodeGen/embed-bitcode-marker-with-nonzero-as.c

Source group: `group-005766-8fbf96395fc4`
Grouped report: `Docs/researches/groups/group-005766-8fbf96395fc4_research.md`

## `sources/llvm-project/clang/test/CodeGen/embed-bitcode-marker-with-nonzero-as.c`
Purpose: verifies `-fembed-bitcode=marker` works when globals live in nonzero address spaces, as in HIP/SPIRV-style device code. Symbol `foo` with `__attribute__((managed))` drives `@llvm.embedded.module`, `@llvm.cmdline`, and `@llvm.compiler.used` address-space casting.
