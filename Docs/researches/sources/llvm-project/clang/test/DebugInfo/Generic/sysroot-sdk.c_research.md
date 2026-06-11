# Research: sources/llvm-project/clang/test/DebugInfo/Generic/sysroot-sdk.c

Source group: `group-005802-9949ec4eac10`
Grouped report: `Docs/researches/groups/group-005802-9949ec4eac10_research.md`

## `sources/llvm-project/clang/test/DebugInfo/Generic/sysroot-sdk.c`
Purpose: verifies `sysroot` and derived `sdk` fields are present only under LLDB tuning. Important config is `-isysroot /CLANG_SYSROOT/MacOSX.sdk` and `-debugger-tuning=lldb|gdb`. Integration is debugger-specific compile-unit metadata enrichment; risk is tuning-policy changes.
