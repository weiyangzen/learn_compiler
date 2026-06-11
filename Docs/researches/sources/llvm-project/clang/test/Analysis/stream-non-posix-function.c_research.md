# Research: sources/llvm-project/clang/test/Analysis/stream-non-posix-function.c

Source group: `group-005047-113b6c8ceb59`
Grouped report: `Docs/researches/groups/group-005047-113b6c8ceb59_research.md`

## `sources/llvm-project/clang/test/Analysis/stream-non-posix-function.c`
- Purpose: ensures stream/leak modeling does not attach to user declarations that only happen to reuse POSIX function names with incompatible signatures.
- Important config/symbols: redeclares fake `tmpfile`, `fopen`, and `fdopen` with wrong arities under `-fno-builtin`; expected result is no diagnostics.
- Dependencies/integration: guards the dispatch layer that recognizes standard library functions by both name and signature.
- Risks/study notes: important for avoiding false positives in mixed or nonstandard codebases; the analyzer must not assume ownership or stream semantics from names alone.
