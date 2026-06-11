# Research: sources/llvm-project/clang/test/CodeGen/bit-int-ubsan.c

Source group: `group-005753-c2a9a2cb9504`
Grouped report: `Docs/researches/groups/group-005753-c2a9a2cb9504_research.md`

## `sources/llvm-project/clang/test/CodeGen/bit-int-ubsan.c`
Purpose: checks UBSan type-descriptor emission and instrumentation coverage for `_BitInt` under many sanitizer categories. Key symbols are `float_divide_by_zero`, `integer_divide_by_zero`, `implicit_*_truncation`, `array_bounds`, `float_cast_overflow`, and `negative_shift*`, with expected constant descriptors for `_BitInt(N)` types. Integration is sanitizer metadata/codegen for new integer types; risk is exact-constant brittleness and target dependence.
