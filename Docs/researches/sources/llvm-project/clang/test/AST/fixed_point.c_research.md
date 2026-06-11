# Research: sources/llvm-project/clang/test/AST/fixed_point.c

Source group: `group-005032-fa165dc8303b`
Grouped report: `Docs/researches/groups/group-005032-fa165dc8303b_research.md`

## `sources/llvm-project/clang/test/AST/fixed_point.c`
Large AST-dump test for fixed-point types and literals in C with `-ffixed-point`. It covers every signed/unsigned/saturated `_Accum`/`_Fract` spelling, mixes with qualifiers/`_Atomic`, typedef propagation, and many literal forms/exponents/rounding edge cases; role is both parser/type-printer coverage and fixed-point literal semantic validation.
