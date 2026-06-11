# Research: sources/llvm-project/clang/test/Sema/PowerPC/builtins-ppc-xlcompat-cas-error.c

Source group: `group-006041-20cea94e63dc`
Grouped report: `Docs/researches/groups/group-006041-20cea94e63dc_research.md`

## `sources/llvm-project/clang/test/Sema/PowerPC/builtins-ppc-xlcompat-cas-error.c`
Purpose: negative type-checking for XL-compatible compare-and-swap builtins. Important symbols are `__compare_and_swap` and `__compare_and_swaplp`, intentionally passed mismatched pointer element types. Role: builtin prototype enforcement for AIX compatibility shims.
