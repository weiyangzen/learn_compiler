# Research: sources/llvm-project/clang/test/Analysis/stream.cpp

Source group: `group-005047-113b6c8ceb59`
Grouped report: `Docs/researches/groups/group-005047-113b6c8ceb59_research.md`

## `sources/llvm-project/clang/test/Analysis/stream.cpp`
- Purpose: confirms the stream checker ignores unrelated C++ overloads named `fopen` while still diagnosing real C-style stream leaks.
- Important config/symbols: fake overload `void *fopen(X, const char *)` allocates with `new`; real `extern FILE *fopen(const char *, const char *)` remains the target for leak modeling in `f2`.
- Dependencies/integration: exercises overload resolution and checker dispatch in C++.
- Risks/study notes: protects against name-based false positives in overloaded contexts; only the exact stream-opening signature should create tracked stream ownership.
