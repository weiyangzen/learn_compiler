# Research: sources/llvm-project/clang/test/Sema/warn-nontrivial-struct-memaccess-ptrauth.c

Source group: `group-006060-b3a6baba302d`
Grouped report: `Docs/researches/groups/group-006060-b3a6baba302d_research.md`

## `sources/llvm-project/clang/test/Sema/warn-nontrivial-struct-memaccess-ptrauth.c`
Targets AArch64/arm64 pointer-authentication configurations and checks that authenticated-pointer fields make structs non-trivial for raw memory ops. Key symbols are `AQ` / `IQ` `__ptrauth(...)` qualifiers and nested structs whose copy-triviality differs between C and C++ diagnostics. Integration role is ABI/tooling-sensitive warning coverage for `memset`/`bzero`/`memcpy`/`memmove`; risk is target dependence and language-mode differences.
