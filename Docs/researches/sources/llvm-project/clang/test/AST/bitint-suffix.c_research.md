# Research: sources/llvm-project/clang/test/AST/bitint-suffix.c

Source group: `group-005032-fa165dc8303b`
Grouped report: `Docs/researches/groups/group-005032-fa165dc8303b_research.md`

## `sources/llvm-project/clang/test/AST/bitint-suffix.c`
C2x AST-dump test for `wb`/`uwb` literal suffix typing. It uses many `typeof(...)` typedefs to assert the exact `_BitInt(N)` or `unsigned _BitInt(N)` widths chosen for zero, negative zero, small literals, and values beyond `uintmax_t`; role is literal-type inference coverage.
