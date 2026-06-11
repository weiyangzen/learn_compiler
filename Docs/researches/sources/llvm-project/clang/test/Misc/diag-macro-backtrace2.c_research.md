# Research: sources/llvm-project/clang/test/Misc/diag-macro-backtrace2.c

Source group: `group-005836-e5a8f6fca53e`
Grouped report: `Docs/researches/groups/group-005836-e5a8f6fca53e_research.md`

## `sources/llvm-project/clang/test/Misc/diag-macro-backtrace2.c`
- Purpose/integration: regression for macro backtraces through simple object-like to function-like chains, covering both an error and an unused-expression warning.
- Risks/study notes: checks note ordering and exact macro-hop attribution.
