# Research: sources/llvm-project/clang/test/Sema/alignas.c

Source group: `group-006046-001ddfd99e94`
Grouped report: `Docs/researches/groups/group-006046-001ddfd99e94_research.md`

## `sources/llvm-project/clang/test/Sema/alignas.c`
C11/C23 `_Alignas`/`alignas` semantic test. It checks illegal alignments, minimum alignment behavior, disallowed use on bit-fields, typedefs, parameters, and `register` vars, then uses static assertions to confirm resulting alignment/size. Study note: the file also intentionally hits GNU-extension warnings when `alignof` is applied to expressions under older syntax modes.
