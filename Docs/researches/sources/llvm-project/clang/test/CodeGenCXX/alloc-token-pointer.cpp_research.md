# Research: sources/llvm-project/clang/test/CodeGenCXX/alloc-token-pointer.cpp

Source group: `group-005779-f4b4783ba563`
Grouped report: `Docs/researches/groups/group-005779-f4b4783ba563_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/alloc-token-pointer.cpp`
- Purpose: Sanitizer frontend test ensuring allocation calls get `!alloc_token` metadata inferred from the allocated pointee type.
- Key points: covers `malloc`, `new`, array new, `__builtin_operator_new`, casts, structs with pointer fields, classes with virtual pointers, `uintptr_t`, and atomic pointer-containing structs; metadata nodes encode type spelling plus “contains pointer” classification. Risks/study notes: inference follows destination type/cast context in several cases, and incomplete types are intentionally not supported.
