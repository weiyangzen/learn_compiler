# Research: sources/llvm-project/clang/test/Parser/pragma-attribute-declspec.cpp

Source group: `group-006021-96852bca899e`
Grouped report: `Docs/researches/groups/group-006021-96852bca899e_research.md`

## `sources/llvm-project/clang/test/Parser/pragma-attribute-declspec.cpp`
- Purpose: `#pragma clang attribute` coverage for `__declspec` attributes in MS mode.
- Key details: `dllexport` on functions is accepted; conflicting `dllexport, dllimport` parses; unsupported `align` is rejected; empty `__declspec()` is a no-op.
- Integration/risk/study notes: integration point between generic pragma attribute machinery and MS attribute parsing.
