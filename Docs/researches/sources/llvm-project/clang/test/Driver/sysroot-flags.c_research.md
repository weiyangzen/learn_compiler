# Research: sources/llvm-project/clang/test/Driver/sysroot-flags.c

Source group: `group-005819-7170f58a472f`
Grouped report: `Docs/researches/groups/group-005819-7170f58a472f_research.md`

## `sources/llvm-project/clang/test/Driver/sysroot-flags.c`
Purpose: validates combined handling of `--sysroot` and `-isysroot`. Important behavior is that `-isysroot` controls header search while `--sysroot` is also forwarded to GCC/link phases, and both separated and `=` spellings work; integration role is clean separation of header vs system-library roots. Risk: sysroot precedence bugs are common in cross-compilation.
