# Research: sources/llvm-project/clang/test/Sema/i386-linux-android.c

Source group: `group-006054-2cb2a6a25d76`
Grouped report: `Docs/researches/groups/group-006054-2cb2a6a25d76_research.md`

## `sources/llvm-project/clang/test/Sema/i386-linux-android.c`
Purpose: ABI sanity check for `long double` size and alignment on `i386-linux-android`. Important symbols/config: two `extern int` array-size assertions and `expected-no-diagnostics`; integration role is target data layout coverage exposed through Sema constant expressions; risk/study note: any Android ABI drift would surface here immediately.
