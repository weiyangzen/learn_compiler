# Research: sources/llvm-project/clang/test/Sema/format-strings-fixit.c

Source group: `group-006053-011995a268a7`
Grouped report: `Docs/researches/groups/group-006053-011995a268a7_research.md`

## `sources/llvm-project/clang/test/Sema/format-strings-fixit.c`
Large fix-it test for format warnings that can be mechanically rewritten. `test` and `test2` cover scalar types, flags, positional arguments, bad length modifiers, typedef-backed integer types, string/pointer cases, and many `scanf` corrections; `CHECK` lines validate the exact transformed source. Integration role is not just diagnosis but rewrite policy, so risk is especially high around preserving original specifier intent and formatting.
