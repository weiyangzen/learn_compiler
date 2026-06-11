# Research: sources/llvm-project/clang/test/Sema/format-fixed-point.c

Source group: `group-006053-011995a268a7`
Grouped report: `Docs/researches/groups/group-006053-011995a268a7_research.md`

## `sources/llvm-project/clang/test/Sema/format-fixed-point.c`
Format-check test for fixed-point types when `-ffixed-point` is enabled, with a fallback mode where `%r/%R/%k/%K` are invalid. The many `_Fract`/`_Accum` globals and tests `test_invalid_args`, `test_fixed_point_specifiers`, and `test_length_modifiers_and_flags` lock specifier/type matching, length modifiers, and undefined flag combinations. Integration role is format-string support for fixed-point extensions.
