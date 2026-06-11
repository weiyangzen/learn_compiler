# Research: sources/llvm-project/clang/test/Sema/format-strings-ms.c

Source group: `group-006053-011995a268a7`
Grouped report: `Docs/researches/groups/group-006053-011995a268a7_research.md`

## `sources/llvm-project/clang/test/Sema/format-strings-ms.c`
MSVC-format dialect test under `-fms-compatibility`, with an alternate non-ISO-warning mode. It covers `%I/%I32/%I64`, `%w` wide-char/string forms, `%hC/%hS`, and `%Z` in `signed_test`, `unsigned_test`, `w_test`, `h_test`, and `z_test`. Integration role is Windows/MSVC-specific format parsing and type checking.
