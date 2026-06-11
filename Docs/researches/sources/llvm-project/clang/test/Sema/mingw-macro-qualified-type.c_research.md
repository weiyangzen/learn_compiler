# Research: sources/llvm-project/clang/test/Sema/mingw-macro-qualified-type.c

Source group: `group-006055-c05e045d60a9`
Grouped report: `Docs/researches/groups/group-006055-c05e045d60a9_research.md`

## `sources/llvm-project/clang/test/Sema/mingw-macro-qualified-type.c`
- Purpose: ensures builtin attributes like `__stdcall` are not mistaken for user macros during macro-qualified type wrapping on MinGW.
- Key symbols: `WINAPI`, `CALLBACK`, function-pointer typedef `PSYMBOLSERVERCALLBACKPROC`.
- Integration/risk/study: protects token/source-location handling in qualified-type printing and macro attribution; no diagnostics expected.
