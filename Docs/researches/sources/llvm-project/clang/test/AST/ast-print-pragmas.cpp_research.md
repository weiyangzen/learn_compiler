# Research: sources/llvm-project/clang/test/AST/ast-print-pragmas.cpp

Source group: `group-005032-fa165dc8303b`
Grouped report: `Docs/researches/groups/group-005032-fa165dc8303b_research.md`

## `sources/llvm-project/clang/test/AST/ast-print-pragmas.cpp`
Tests printing of non-OpenACC pragmas, mainly `#pragma clang loop` variants and MSVC `#pragma init_seg`. It verifies loop hint forms (`vectorize_width`, `interleave_count`, `vectorize/distribute/interleave/vectorize_predicate`) and Windows-specific translation of `init_seg(compiler)` to `.CRT$XCC`; integration-wise this covers frontend pragma canonicalization outside AST node attributes, with target- and mode-specific brittleness.
