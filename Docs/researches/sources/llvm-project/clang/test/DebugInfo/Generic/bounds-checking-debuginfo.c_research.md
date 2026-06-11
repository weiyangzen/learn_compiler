# Research: sources/llvm-project/clang/test/DebugInfo/Generic/bounds-checking-debuginfo.c

Source group: `group-005802-9949ec4eac10`
Grouped report: `Docs/researches/groups/group-005802-9949ec4eac10_research.md`

## `sources/llvm-project/clang/test/DebugInfo/Generic/bounds-checking-debuginfo.c`
Purpose: large end-to-end check for array-bounds sanitizer instrumentation annotated with debug info in both trap and handler modes. Important configuration is `-fsanitize=array-bounds`, `-fsanitize-trap`, `-fsanitize-annotate-debug-info`, and the artificial inline frames `__ubsan_check_array_bounds` / trap message subprograms. Integration covers frontend sanitizer insertion, `!nosanitize`, branch weights, and inlined-at debug locations; risk is high because exact IR, metadata numbering patterns, and artificial frame naming are tightly asserted.
