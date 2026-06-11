# Research: sources/llvm-project/clang/test/Driver/solaris-ld-sanitizer.c

Source group: `group-005819-7170f58a472f`
Grouped report: `Docs/researches/groups/group-005819-7170f58a472f_research.md`

## `sources/llvm-project/clang/test/Driver/solaris-ld-sanitizer.c`
Purpose: verifies Solaris-only linker workarounds for sanitizer builds. Key behaviors are `-z relax=transtls` only for Solaris x86_64 UBSan with native `ld`, not `gld`, and `-z now` only for 32-bit Solaris ASan with shared runtime; integration role is linker-quirk policy in the Solaris toolchain. Risk: highly specific platform heuristics can silently regress without this test.
