# Research: sources/llvm-project/clang/test/Analysis/inline-plist.c

Source group: `group-005041-5a5a3e3c43a4`
Grouped report: `Docs/researches/groups/group-005041-5a5a3e3c43a4_research.md`

## `sources/llvm-project/clang/test/Analysis/inline-plist.c`
Purpose: checks that inlined diagnostics and path notes are consistent between text and plist outputs, including ordinary calls and blocks. Important symbols are `foo`, `has_bug`, `triggers_bug`, `bar`, and the `test_block_*` cases, which cover argument propagation, null assumptions, return-value notes, `__block` capture, and block parameter mutation. Dependencies are `core.NullDereference`, `core.DivideZero`, `-fblocks`, plist normalization, and `suppress-null-return-paths=false`. Study note: this is a report-format contract test as much as a semantic one; path-note wording and event ordering matter.
