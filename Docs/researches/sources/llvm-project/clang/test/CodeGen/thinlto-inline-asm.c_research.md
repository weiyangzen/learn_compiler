# Research: sources/llvm-project/clang/test/CodeGen/thinlto-inline-asm.c

Source group: `group-005776-1bf0a72588ea`
Grouped report: `Docs/researches/groups/group-005776-1bf0a72588ea_research.md`

## `sources/llvm-project/clang/test/CodeGen/thinlto-inline-asm.c`
Purpose: checks that module-level inline asm is still parsed with AT&T syntax even when `-mllvm -x86-asm-syntax=intel` is present. Symbols are `foo` and asm-defined `bar`; integration point is ThinLTO bitcode emission plus `llvm-lto2 dump-symtab`, and the risk is command-line asm-syntax leakage into module asm parsing.
