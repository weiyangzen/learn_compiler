# Research: sources/llvm-project/clang/test/Sema/attr-disable-tail-calls.c

Source group: `group-006048-b2057e6615c2`
Grouped report: `Docs/researches/groups/group-006048-b2057e6615c2_research.md`

## `sources/llvm-project/clang/test/Sema/attr-disable-tail-calls.c`
Purpose: regression test for `disable_tail_calls` syntax, subject kind, and incompatibility with `naked`. Important symbols are `foo1`..`foo5` and a global variable misuse. Integration role: ensures codegen-affecting attributes reject illegal combinations early in Sema. Study note: both declaration orders for the `naked` conflict are covered.
