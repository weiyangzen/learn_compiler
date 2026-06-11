# Research: sources/llvm-project/clang/test/Sema/alloc-align-attr.c

Source group: `group-006046-001ddfd99e94`
Grouped report: `Docs/researches/groups/group-006046-001ddfd99e94_research.md`

## `sources/llvm-project/clang/test/Sema/alloc-align-attr.c`
Validator for `alloc_align`. It checks application only to pointer-returning function types, parameter index bounds, integer-typed parameter requirements, correct arity, and runtime call-site warnings when the inferred alignment argument is not a power of two or is too large. Integration spans declaration checking and use-site diagnostics based on attribute metadata.
