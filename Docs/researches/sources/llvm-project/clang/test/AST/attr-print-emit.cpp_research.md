# Research: sources/llvm-project/clang/test/AST/attr-print-emit.cpp

Source group: `group-005032-fa165dc8303b`
Grouped report: `Docs/researches/groups/group-005032-fa165dc8303b_research.md`

## `sources/llvm-project/clang/test/AST/attr-print-emit.cpp`
AST-printer regression for a wide spread of declaration attributes and their emitted parameter indices. It covers `assume_aligned`, `xray_log_args`, `alloc_size`, `format`, `nonnull`, ownership/type-tag attrs, GNU/C++11 `annotate`, and member-function index shifting due to implicit `this`; study note: this file is especially useful when changing attribute pretty-printing or parameter-number rebasing logic.
