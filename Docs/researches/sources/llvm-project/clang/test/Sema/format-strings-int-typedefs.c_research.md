# Research: sources/llvm-project/clang/test/Sema/format-strings-int-typedefs.c

Source group: `group-006053-011995a268a7`
Grouped report: `Docs/researches/groups/group-006053-011995a268a7_research.md`

## `sources/llvm-project/clang/test/Sema/format-strings-int-typedefs.c`
Format-check test for standard typedef names like `size_t`, `intmax_t`, `ptrdiff_t`, and `wchar_t`, including shadowing them to `void *`. `test` ensures Clang diagnoses against the true underlying meaning of the specifier, not just the typedef spelling in source. Integration role is robust format-type resolution through typedef layers.
