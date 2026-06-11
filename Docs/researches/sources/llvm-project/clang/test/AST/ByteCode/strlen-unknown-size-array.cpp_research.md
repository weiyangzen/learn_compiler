# Research: sources/llvm-project/clang/test/AST/ByteCode/strlen-unknown-size-array.cpp

Source group: `group-005013-09aa7614c4ef`
Grouped report: `Docs/researches/groups/group-005013-09aa7614c4ef_research.md`

## `sources/llvm-project/clang/test/AST/ByteCode/strlen-unknown-size-array.cpp`
- Purpose: minimal regression that `__builtin_strlen` / `__builtin_strcpy` on an external array of unknown bound do not crash the bytecode interpreter. Both interpreters are expected to emit no diagnostics.
- Important symbols are `extern const char s[]` and `foo(char *x)`. Integration role is pure crash-proofing around unknown-size external declarations; no semantic oracle beyond “does not crash”.
