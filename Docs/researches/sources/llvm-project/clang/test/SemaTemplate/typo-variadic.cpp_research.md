# Research: sources/llvm-project/clang/test/SemaTemplate/typo-variadic.cpp

Source group: `group-006096-c10e9f7e65af`
Grouped report: `Docs/researches/groups/group-006096-c10e9f7e65af_research.md`

## `sources/llvm-project/clang/test/SemaTemplate/typo-variadic.cpp`
Purpose: tiny regression ensuring typo recovery does not mis-handle variadic-looking `s...` at global scope. There are no supporting symbols beyond the ill-formed expression `m(s...)`. Study note: this is parser/diagnostic hardening, not template semantics proper.
