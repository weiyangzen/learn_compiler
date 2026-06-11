# Research: sources/llvm-project/clang/test/Parser/recovery-after-expected-unqualified-id.cpp

Source group: `group-006021-96852bca899e`
Grouped report: `Docs/researches/groups/group-006021-96852bca899e_research.md`

## `sources/llvm-project/clang/test/Parser/recovery-after-expected-unqualified-id.cpp`
- Purpose: confirms parser recovers after an initial top-level “expected unqualified-id” error.
- Key details: after the bad `3.2`, an `extern "C"` block and a later `Int foo();` must still parse correctly.
- Integration/risk/study notes: minimal recovery-quality regression.
