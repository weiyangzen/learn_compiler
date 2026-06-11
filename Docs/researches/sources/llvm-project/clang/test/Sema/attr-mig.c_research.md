# Research: sources/llvm-project/clang/test/Sema/attr-mig.c

Source group: `group-006048-b2057e6615c2`
Grouped report: `Docs/researches/groups/group-006048-b2057e6615c2_research.md`

## `sources/llvm-project/clang/test/Sema/attr-mig.c`
Purpose: C semantic test for `mig_server_routine`. Important cases cover wrong subject kind on variables, wrong return types, accepted declarations/definitions returning `kern_return_t`, and wrong-arity rejection. Integration role: validates RPC/MIG-specific routine tagging before any downstream tooling consumes it. Study note: forward declarations and definitions are both exercised to ensure attribute acceptance is not definition-only.
