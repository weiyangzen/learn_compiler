# Research: sources/llvm-project/clang/test/Sema/address-unaligned.c

Source group: `group-006046-001ddfd99e94`
Grouped report: `Docs/researches/groups/group-006046-001ddfd99e94_research.md`

## `sources/llvm-project/clang/test/Sema/address-unaligned.c`
Positive test for Microsoft-style `__unaligned` interacting with packed structs. `foo(__unaligned S1 *s1)` passes `&s1->x` to `bar(__unaligned int *)` without diagnostics, showing the qualifier carries the misalignment contract. Integration is specific to MS extensions in semantic type checking.
