# Research: sources/llvm-project/clang/test/Sema/amdgcn-va-list-type.c

Source group: `group-006046-001ddfd99e94`
Grouped report: `Docs/researches/groups/group-006046-001ddfd99e94_research.md`

## `sources/llvm-project/clang/test/Sema/amdgcn-va-list-type.c`
Positive smoke test that a simple `typedef char* va_list;` works with AMDGCN and SPIR-V AMD triples. `foo(...)` uses `__builtin_va_start/__builtin_va_end` and expects no diagnostics. Integration role is preserving backend-specific builtin support for variadics.
