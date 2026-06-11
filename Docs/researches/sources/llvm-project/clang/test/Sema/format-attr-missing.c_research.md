# Research: sources/llvm-project/clang/test/Sema/format-attr-missing.c

Source group: `group-006053-011995a268a7`
Grouped report: `Docs/researches/groups/group-006053-011995a268a7_research.md`

## `sources/llvm-project/clang/test/Sema/format-attr-missing.c`
C23 test for `-Wmissing-format-attribute` using `[[gnu::format]]` / `[[gnu::format_matches]]` suggestions. Functions `f1`-`f22` cover `printf`, `scanf`, `strftime`, `strfmon`, `va_list` and direct-varargs forwarding patterns, plus mismatched existing annotations. Integration role is format-attribute inference and machine-readable fix-it emission.
