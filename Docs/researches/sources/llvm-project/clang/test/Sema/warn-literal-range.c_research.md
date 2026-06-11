# Research: sources/llvm-project/clang/test/Sema/warn-literal-range.c

Source group: `group-006060-b3a6baba302d`
Grouped report: `Docs/researches/groups/group-006060-b3a6baba302d_research.md`

## `sources/llvm-project/clang/test/Sema/warn-literal-range.c`
Verifies range diagnostics for floating literals under C99 on `x86_64-unknown-linux-gnu`. It covers decimal and hexadecimal constants for `float`, `double`, and `long double`, checking exact underflow / overflow messages against target-specific min/max values. This is a pure semantic-warning regression test; portability risk is target ABI dependence for `long double` bounds.
