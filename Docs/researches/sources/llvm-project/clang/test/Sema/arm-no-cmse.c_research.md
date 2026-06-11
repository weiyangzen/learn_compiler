# Research: sources/llvm-project/clang/test/Sema/arm-no-cmse.c

Source group: `group-006046-001ddfd99e94`
Grouped report: `Docs/researches/groups/group-006046-001ddfd99e94_research.md`

## `sources/llvm-project/clang/test/Sema/arm-no-cmse.c`
Negative/ignored-attribute test when CMSE is not enabled. `cmse_nonsecure_call` on a typedef and `cmse_nonsecure_entry` on a function both warn that the attributes are ignored. Integration role is feature-dependent attribute availability.
