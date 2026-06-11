# Research: sources/llvm-project/clang/test/Sema/c2x-maybe_unused-errors.c

Source group: `group-006051-906907c1e9a5`
Grouped report: `Docs/researches/groups/group-006051-906907c1e9a5_research.md`

## `sources/llvm-project/clang/test/Sema/c2x-maybe_unused-errors.c`
Purpose: negative tests for C23 `[[maybe_unused]]` misuse. Valid struct/field placement is shown first, then an argument-list form and a type-position array declaration are rejected. Integration role: attribute subject validation. Study note: it complements the positive `c2x-maybe_unused.c` file by isolating the invalid placements.
