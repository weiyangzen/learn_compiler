# Research: sources/llvm-project/clang/test/Sema/annotate-type.c

Source group: `group-006046-001ddfd99e94`
Grouped report: `Docs/researches/groups/group-006046-001ddfd99e94_research.md`

## `sources/llvm-project/clang/test/Sema/annotate-type.c`
Extensive test for `[[clang::annotate_type]]`. It validates correct placement on types, multiple constant-expression payload arguments, rejection of GNU spelling, and many invalid placements on declarations/statements plus non-string or non-constexpr arguments. Study note: this is type-annotation semantics, distinct from declaration-level `annotate`.
