# Research: sources/llvm-project/clang/test/SemaCXX/warn-memaccess.cpp

Source group: `group-006082-5406baa9b008`
Grouped report: `Docs/researches/groups/group-006082-5406baa9b008_research.md`

## `sources/llvm-project/clang/test/SemaCXX/warn-memaccess.cpp`
Purpose: checks `-Wnontrivial-memcall` for `bzero`, `memset`, `memcpy`, and `memmove` on non-trivially copyable types. Important distinctions are trivially copyable vs incomplete vs nontrivial classes and explicit `(void*)` casts that silence warnings; integration is type-trait classification on C-library-like calls, relevant to ABI safety because raw memory ops can bypass constructors.
