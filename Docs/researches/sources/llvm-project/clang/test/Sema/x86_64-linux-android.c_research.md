# Research: sources/llvm-project/clang/test/Sema/x86_64-linux-android.c

Source group: `group-006061-fedbe540761f`
Grouped report: `Docs/researches/groups/group-006061-fedbe540761f_research.md`

## `sources/llvm-project/clang/test/Sema/x86_64-linux-android.c`
ABI sanity test for Android x86_64 `long double`: size and alignment must both be 16, and AST printing must preserve an IEEE quad literal accurately. `foo = 1.0E4000L` is the interesting datum; risk is frontend/AST-print drift if target `long double` format changes.
