# Research: sources/llvm-project/clang/test/Lexer/update_consecutive_macro_crash.cpp

Source group: `group-005836-e5a8f6fca53e`
Grouped report: `Docs/researches/groups/group-005836-e5a8f6fca53e_research.md`

## `sources/llvm-project/clang/test/Lexer/update_consecutive_macro_crash.cpp`
- Purpose/integration: crash regression for macro-argument source-location sizing when parser recovery inserts extra parentheses around `int{,}` inside a macro call.
- Risks/study notes: comments explain the invariant violation: written tokens and recovered tokens disagreed, producing bad source-location partitions.
