# Research: sources/llvm-project/clang/test/CodeGen/attr-noundef.cpp

Source group: `group-005753-c2a9a2cb9504`
Grouped report: `Docs/researches/groups/group-005753-c2a9a2cb9504_research.md`

## `sources/llvm-project/clang/test/CodeGen/attr-noundef.cpp`
Purpose: surveys where Clang adds `noundef` in C++ ABI-lowered signatures: structs, unions, `this`, vectors, pointer-like exotic types, member pointers, `nullptr_t`, and `_BitInt`. Key namespaces `check_structs`, `check_unions`, `check_this`, `check_vecs`, and `check_exotic` isolate ABI categories across x86_64 and AArch64. Integration role is ABI contract testing for parameter/return attributes; risk is high because target-specific calling conventions materially change what can be marked `noundef`.
