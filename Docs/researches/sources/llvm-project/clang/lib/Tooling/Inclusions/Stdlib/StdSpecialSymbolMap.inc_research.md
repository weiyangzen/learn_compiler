# Research: sources/llvm-project/clang/lib/Tooling/Inclusions/Stdlib/StdSpecialSymbolMap.inc

Source group: `group-005007-e7a133de192e`
Grouped report: `Docs/researches/groups/group-005007-e7a133de192e_research.md`

## `sources/llvm-project/clang/lib/Tooling/Inclusions/Stdlib/StdSpecialSymbolMap.inc`
Hand-maintained C++ supplement for generated stdlib mappings, covering ambiguous multi-header symbols, missing generated entries, placeholder `_1`...`_29`, macros, `ranges`/iterator customization points, `atomic_*` aliases, and cases where no header should be suggested (`std::get`, `erase`, `make_error_code`, etc.). It integrates into `StandardLibrary.cpp` before generated `StdSymbolMap.inc`/`StdTsSymbolMap.inc`, so ordering and duplication materially affect chosen primary headers and alternate header lists. Main risk is policy complexity encoded as flat data: header preference is positional, cross-version comments document semantic assumptions, and the recognizer’s “first header is primary” behavior makes manual ordering a correctness issue.
