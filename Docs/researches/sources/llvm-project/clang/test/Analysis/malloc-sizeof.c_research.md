# Research: sources/llvm-project/clang/test/Analysis/malloc-sizeof.c

Source group: `group-005042-8bcd702b37d3`
Grouped report: `Docs/researches/groups/group-005042-8bcd702b37d3_research.md`

## `sources/llvm-project/clang/test/Analysis/malloc-sizeof.c`
- Purpose: validates `unix.MallocSizeof` warnings when allocated size expressions are incompatible with the pointee type.
- Key configuration: `unix.MallocSizeof`, `-Wno-alloc-size`.
- Important symbols: mismatched `malloc/calloc/realloc` casts for `long`, `struct A`, `struct B`, pointer constness, and array-size cases.
- Dependencies: standard `stddef.h`.
- Integration role: pins the checker’s type-compatibility rules, including accepted cases such as `sizeof(void*)` for `void**`.
- Risks/study notes: array cases show the checker compares full operand type, not just byte count; const-only differences are intentionally ignored.
