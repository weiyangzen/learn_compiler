# Research: sources/llvm-project/clang/test/Layout/v6-empty.cpp

Source group: `group-005835-295658e31750`
Grouped report: `Docs/researches/groups/group-005835-295658e31750_research.md`

## `sources/llvm-project/clang/test/Layout/v6-empty.cpp`
Purpose: ABI regression test for record layout under `-fclang-abi-compat=6` vs `=7`. Important symbols/config: `Nonempty` is only a bit-field base, `A : Nonempty { int n; }`, `k = sizeof(A)`, and dual `FileCheck` prefixes assert that Clang 6 treated the base as empty and applied EBO while Clang 7 places `n` at offset 4. Dependencies/integration: uses `-fdump-record-layouts` output from `clang_cc1`; this guards ABI-sensitive layout logic. Risks/study notes: the core subtlety is whether a base with only a bit-field counts as empty for inheritance layout.
