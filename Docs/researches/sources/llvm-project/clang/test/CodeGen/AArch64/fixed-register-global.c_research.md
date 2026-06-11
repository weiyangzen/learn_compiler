# Research: sources/llvm-project/clang/test/CodeGen/AArch64/fixed-register-global.c

Source group: `group-005103-af361b4d6523`
Grouped report: `Docs/researches/groups/group-005103-af361b4d6523_research.md`

## `sources/llvm-project/clang/test/CodeGen/AArch64/fixed-register-global.c`
Purpose: regression test for global register variables with `-ffixed-*` on AArch64.
Important symbols/configuration: `register TYPE x15 __asm__("x15");`, `foo()`, and `TYPE` defaulting to `long`. RUN lines check success with `-ffixed-x15` and diagnostics without it or with `TYPE=short`.
Dependencies/integration role: exercises frontend validation that `x15` is only usable as a global register variable when reserved and when the source type size matches the hardware register width.
Risks/study notes: diagnostic-only coverage, not IR coverage. The test is narrow by design: it documents one accepted reservation path and two failure modes.
