# Research: sources/llvm-project/clang/test/CodeGen/kcfi-generalize.c

Source group: `group-005768-7765d6e6a3cd`
Grouped report: `Docs/researches/groups/group-005768-7765d6e6a3cd_research.md`

## `sources/llvm-project/clang/test/CodeGen/kcfi-generalize.c`
Purpose: checks KCFI type hashing when pointer generalization is enabled for indirect-call signatures. Functions `f`, `f2`, `f3`, `g`, and transparent-union `uni` compare generalized vs ungeneralized hashes and emitted `!kcfi_type` metadata. Dependencies are `-fsanitize=kcfi`, trap mode, and `-fsanitize-cfi-icall-generalize-pointers`. Integration role: protects the signature canonicalization stage feeding KCFI hashes. Risk/study note: `const char*` and `char**` are intentionally canonicalized differently from `const int*` unless generalization is enabled.
