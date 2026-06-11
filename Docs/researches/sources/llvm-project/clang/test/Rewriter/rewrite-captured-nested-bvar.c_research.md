# Research: sources/llvm-project/clang/test/Rewriter/rewrite-captured-nested-bvar.c

Source group: `group-006030-054dac8a6db5`
Grouped report: `Docs/researches/groups/group-006030-054dac8a6db5_research.md`

## `sources/llvm-project/clang/test/Rewriter/rewrite-captured-nested-bvar.c`
Purpose: tests Objective-C/C block rewriter handling of nested `__block` captures. Important symbols are nested blocks modifying `BYREF_VAR_CHECK`, `d`, and `e`; `CHECK` looks for generated `__Block_byref_*` wrapper types and capture passing in rewritten C++. Integration role: regression for block-capture rewriting in `-rewrite-objc` mode. Study note: exact rewritten type names are ABI-relevant to the rewriter output.
