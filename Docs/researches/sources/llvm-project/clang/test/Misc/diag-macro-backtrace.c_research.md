# Research: sources/llvm-project/clang/test/Misc/diag-macro-backtrace.c

Source group: `group-005836-e5a8f6fca53e`
Grouped report: `Docs/researches/groups/group-005836-e5a8f6fca53e_research.md`

## `sources/llvm-project/clang/test/Misc/diag-macro-backtrace.c`
- Purpose/integration: verifies unlimited macro backtraces under `-fmacro-backtrace-limit=0`, including token-paste expansion notes.
- Risks/study notes: complements the limited-backtrace tests by fixing the full expansion chain contract.
