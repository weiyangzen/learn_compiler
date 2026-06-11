# Research: sources/llvm-project/clang/test/CodeGen/attr-target-mv-func-ptrs.c

Source group: `group-005753-c2a9a2cb9504`
Grouped report: `Docs/researches/groups/group-005753-c2a9a2cb9504_research.md`

## `sources/llvm-project/clang/test/CodeGen/attr-target-mv-func-ptrs.c`
Purpose: checks how multiversioned function names decay to function pointers on ELF/Mach-O versus Windows. Key symbols are the multiversioned `foo`, typedef `FuncPtr`, `func`, and `bar`, with checks for using `@foo.ifunc` on ifunc platforms and `@foo.resolver` on Windows. Integration is ABI-visible function-pointer semantics for FMV; risk is high because taking a function’s address must pick the dispatch entrypoint, not a variant.
