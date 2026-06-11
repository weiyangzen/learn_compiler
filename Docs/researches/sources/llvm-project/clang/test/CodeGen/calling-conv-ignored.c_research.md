# Research: sources/llvm-project/clang/test/CodeGen/calling-conv-ignored.c

Source group: `group-005759-8884ab781fad`
Grouped report: `Docs/researches/groups/group-005759-8884ab781fad_research.md`

## `sources/llvm-project/clang/test/CodeGen/calling-conv-ignored.c`
Purpose: checks which source calling-convention annotations affect IR on Windows x86 vs x64, and how `-fdefault-calling-conv=vectorcall` changes default calls. Important symbols/configuration: declarations using default, `__stdcall`, `__fastcall`, `__vectorcall`; single caller `bar()`, with distinct `RUN` lines for x86/x64 and vectorcall-default modes. Dependencies/integration: tests ABI lowering, calling-convention selection, and decorated symbol naming. Risks/study notes: x64 intentionally ignores most per-function x86 conventions except vectorcall; the file is a clear ABI matrix for that rule.
