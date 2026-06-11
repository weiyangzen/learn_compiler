# Research: sources/llvm-project/clang/test/Lexer/minimize_source_to_dependency_directives_invalid_macro_name.c

Source group: `group-005836-e5a8f6fca53e`
Grouped report: `Docs/researches/groups/group-005836-e5a8f6fca53e_research.md`

## `sources/llvm-project/clang/test/Lexer/minimize_source_to_dependency_directives_invalid_macro_name.c`
- Purpose/integration: confirms minimized-source printing preserves even malformed directives like `#define 0 0` rather than dropping them.
- Risks/study notes: shows the minimizer is syntactic and recovery-oriented, not a semantic validator.
