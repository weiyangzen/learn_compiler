# Research: sources/llvm-project/clang/test/PCH/unsafe-buffer-usage-pragma-pch-complex.cpp

Source group: `group-006019-712e0a0755ad`
Grouped report: `Docs/researches/groups/group-006019-712e0a0755ad_research.md`

## `sources/llvm-project/clang/test/PCH/unsafe-buffer-usage-pragma-pch-complex.cpp`
Purpose: tests `#pragma clang unsafe_buffer_usage begin/end` behavior across nested textual includes and stacked PCHs. The split inputs place unsafe accesses both inside and outside opt-out regions in `textual_1.h`, `textual_2.h`, `pch_1.h`, and `pch_2.h`; the final TU expects warnings only for the non-suppressed lines. Integration role is cross-file diagnostic suppression state through serialized AST boundaries.
