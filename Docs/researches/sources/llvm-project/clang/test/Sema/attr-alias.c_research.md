# Research: sources/llvm-project/clang/test/Sema/attr-alias.c

Source group: `group-006047-b1010955bbc6`
Grouped report: `Docs/researches/groups/group-006047-b1010955bbc6_research.md`

## `sources/llvm-project/clang/test/Sema/attr-alias.c`
Purpose: single-target negative test proving `alias` is unsupported on Darwin. Important symbols are `g` and aliased `f`. Dependency is Darwin triple behavior. Integration role: platform gating for an ELF-only attribute. Risk/study note: intentionally tiny.
