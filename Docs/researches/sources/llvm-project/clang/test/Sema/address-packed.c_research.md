# Research: sources/llvm-project/clang/test/Sema/address-packed.c

Source group: `group-006046-001ddfd99e94`
Grouped report: `Docs/researches/groups/group-006046-001ddfd99e94_research.md`

## `sources/llvm-project/clang/test/Sema/address-packed.c`
Comprehensive warning test for taking addresses of packed members. It covers direct/indirect member access, typedefs, unions, nested packed fields, anonymous unions, aligned packed structs, array elements, flexible-layout cases, and explicit casts to `void*`/`intptr_t` that intentionally suppress warnings. This file is central to Clang’s packed-member diagnostic policy; risk is high because warning suppression depends on subtle expression forms and alignment overrides.
