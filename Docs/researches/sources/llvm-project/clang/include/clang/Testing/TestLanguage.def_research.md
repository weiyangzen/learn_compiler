# Research: sources/llvm-project/clang/include/clang/Testing/TestLanguage.def

Source group: `group-004817-7aa4db8eb0fb`
Grouped report: `Docs/researches/groups/group-004817-7aa4db8eb0fb_research.md`

## `sources/llvm-project/clang/include/clang/Testing/TestLanguage.def`
- X-macro table defining supported C/C++ test language modes, compile-flag spellings, and monotonically increasing per-language version indices.
- Provides separate `TESTLANGUAGE_C` and `TESTLANGUAGE_CXX` expansions, enabling callers to build enums or predicates without duplicating the matrix.
- Study note: ordering indices, not numeric standard values alone, drive “or later” checks in generated code.
