# Research: sources/llvm-project/clang/test/Sema/attr-musttail.cpp

Source group: `group-006049-6f7c267cfa1e`
Grouped report: `Docs/researches/groups/group-006049-6f7c267cfa1e_research.md`

## `sources/llvm-project/clang/test/Sema/attr-musttail.cpp`
Purpose: minimal C++ test for `[[clang::musttail]]` interacting with `not_tail_called`. `foo1` is marked `not_tail_called`, `foo2` attempts a musttail return, and the expected failure is surfaced as signature incompatibility; risk is diagnostic wording obscuring the real tail-call prohibition source, but the file clearly anchors the regression.
