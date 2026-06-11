# Research: sources/llvm-project/llvm/include/llvm/ADT/SmallString.h

Source group: `group-006154-8c6923bab579`
Grouped report: `Docs/researches/groups/group-006154-8c6923bab579_research.md`

## `sources/llvm-project/llvm/include/llvm/ADT/SmallString.h`
Purpose: string-oriented veneer over `SmallVector<char, N>` that adds `StringRef` construction, assignment, append, search, compare, predicate, substring, and conversion utilities. Important APIs are `assign`/`append` overloads for `StringRef` and initializer lists, `str()`, `c_str()`, implicit `StringRef` conversion, and `operator+=` for text growth.

Dependencies and integration: it depends only on `SmallVector` and `StringRef`, so it is a common stack-friendly string buffer in LLVM APIs that accept or return non-owning string views. Risks/study notes: null termination is not a persistent invariant except when `c_str()` temporarily enforces it via push/pop, implicit `StringRef` conversion means lifetime follows the buffer, and embedded NUL bytes are allowed because storage is raw bytes rather than a C-string abstraction.
