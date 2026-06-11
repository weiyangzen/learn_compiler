# Research: sources/llvm-project/clang/test/Analysis/malloc-annotations.cpp

Source group: `group-005042-8bcd702b37d3`
Grouped report: `Docs/researches/groups/group-005042-8bcd702b37d3_research.md`

## `sources/llvm-project/clang/test/Analysis/malloc-annotations.cpp`
- Purpose: C++ method-form counterpart to C ownership-attribute tests.
- Key configuration: `core`, unreachable-code, `unix.Malloc`, optimistic modeling.
- Important symbols: `MemoryAllocator::my_malloc/my_free/my_hold` and `af*` test functions.
- Dependencies: member-function attributes use argument index `2` because of the implicit `this`.
- Integration role: ensures ownership annotations work through C++ instance methods and pointer-to-field escapes.
- Risks/study notes: behavior mirrors the C file but specifically guards argument-index handling on methods.
