# Research: sources/llvm-project/clang/test/Preprocessor/has_c_attribute.c

Source group: `group-006023-feef051617d2`
Grouped report: `Docs/researches/groups/group-006023-feef051617d2_research.md`

## `sources/llvm-project/clang/test/Preprocessor/has_c_attribute.c`
Purpose: C-mode coverage for `__has_c_attribute`, including standard attributes, GNU/vendor namespaces, unsupported names, and macro-expanded scoped names. Important symbols/configuration: year values for `fallthrough`, `nodiscard`, `deprecated`, `maybe_unused`, plus `clang::annotate`. Dependencies: C23/C2x attribute table and query implementation. Integration role: portable C attribute probing. Risks: standards-year values are fixed ABI; vendor-support policy can change. Study notes: unlike C++, plain `clang::warn_unused_result` returns `0` here while `gnu::warn_unused_result` is supported.
