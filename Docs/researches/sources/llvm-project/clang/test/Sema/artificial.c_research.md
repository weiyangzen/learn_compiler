# Research: sources/llvm-project/clang/test/Sema/artificial.c

Source group: `group-006046-001ddfd99e94`
Grouped report: `Docs/researches/groups/group-006046-001ddfd99e94_research.md`

## `sources/llvm-project/clang/test/Sema/artificial.c`
Simple attribute validator for `artificial`. An inline function may carry the attribute, but a non-inline function warns that the attribute only applies to inline functions. Integration is straightforward declaration-attribute checking.
