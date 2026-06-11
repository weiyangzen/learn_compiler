# Research: sources/llvm-project/clang/test/Sema/attr-notail.c

Source group: `group-006049-6f7c267cfa1e`
Grouped report: `Docs/researches/groups/group-006049-6f7c267cfa1e_research.md`

## `sources/llvm-project/clang/test/Sema/attr-notail.c`
Purpose: validates `not_tail_called` compatibility rules and basic subject/arity checks. The key cases are incompatibility with `always_inline`, rejection on variables, and no-argument enforcement; ABI relevance is direct because it constrains tail-call optimization.
