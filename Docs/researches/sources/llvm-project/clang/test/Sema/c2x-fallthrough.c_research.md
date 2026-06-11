# Research: sources/llvm-project/clang/test/Sema/c2x-fallthrough.c

Source group: `group-006051-906907c1e9a5`
Grouped report: `Docs/researches/groups/group-006051-906907c1e9a5_research.md`

## `sources/llvm-project/clang/test/Sema/c2x-fallthrough.c`
Purpose: validate C23 `[[fallthrough]]` placement and subject rules. It checks correct use in switches, misuse inside loops/labels/declarations/expressions, duplicate attributes, and a few known FIXME holes. Integration role: statement-attribute semantic checking for C23. Study note: “directly precede a switch label” is the central rule; many cases are crafted to ensure parser acceptance still leads to precise semantic rejection.
