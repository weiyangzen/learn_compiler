# Research: sources/llvm-project/clang/test/Sema/attr-deprecated-c2x.c

Source group: `group-006048-b2057e6615c2`
Grouped report: `Docs/researches/groups/group-006048-b2057e6615c2_research.md`

## `sources/llvm-project/clang/test/Sema/attr-deprecated-c2x.c`
Purpose: C2x/C23 `[[deprecated]]` coverage for functions, variables, struct members, typedefs, and messages. Important symbols are `f`, `g`, `var`, `old_fn`, `foo::x`, `foo_dep`, `bar_dep`, and `i`; it also checks that the GNU-style replacement-argument extension is rejected in standard spelling. Integration role: verifies standard-attribute propagation through redeclarations and member/typedef usage. Study note: deprecated entities may use themselves without warning, matching the GNU behavior test.
