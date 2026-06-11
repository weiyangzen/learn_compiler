# Research: sources/llvm-project/clang/test/Sema/array-constraint.c

Source group: `group-006046-001ddfd99e94`
Grouped report: `Docs/researches/groups/group-006046-001ddfd99e94_research.md`

## `sources/llvm-project/clang/test/Sema/array-constraint.c`
General C array-constraint validator. It rejects arrays of incomplete types/functions, warns on arrays of structs with flexible array members, checks non-integer/negative/zero sizes, forbids VLAs at file scope, and surfaces qualifier-loss when passing string literals/const arrays. This is a broad standards-conformance file for array declarators.
