# Research: sources/llvm-project/clang/test/CXX/drs/cwg10xx.cpp

Source group: `group-005092-83e5d8519f24`
Grouped report: `Docs/researches/groups/group-005092-83e5d8519f24_research.md`

## `sources/llvm-project/clang/test/CXX/drs/cwg10xx.cpp`
Purpose: omnibus regression file for CWG issues in the 1000-range. The visible cases cover template-template ambiguity (`cwg1004`), alias-declaration attributes (`cwg1042`), const return type deduction in lambdas (`cwg1048`), a volatile-value FIXME (`cwg1054`), and aggregate/list-init effects from `initializer_list` (`cwg1070`). Integration is multi-standard conformance; `expected` prefixes split behavior by language version.
