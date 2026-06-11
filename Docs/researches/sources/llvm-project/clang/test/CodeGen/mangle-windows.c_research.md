# Research: sources/llvm-project/clang/test/CodeGen/mangle-windows.c

Source group: `group-005769-b7acb3fbb030`
Grouped report: `Docs/researches/groups/group-005769-b7acb3fbb030_research.md`

## `sources/llvm-project/clang/test/CodeGen/mangle-windows.c`
Purpose: comprehensive Windows x86/x64 mangling and calling-convention test across MSVC, MinGW, Cygwin, and ELF-flavored MSVC targets. Important symbols are `f1`-`f12` and `v1`-`v7`, exercising `__stdcall`, `__fastcall`, and `__vectorcall`; checks also cover target datalayout differences and argument byte-count decorations like `@f9@20` or `v2@@8`. Integration role: this is a broad ABI surface test spanning symbol spelling, IR CCs, and 32-bit versus 64-bit conventions. Risk: dense platform coverage means one ABI policy change can require many synchronized expectation updates.
