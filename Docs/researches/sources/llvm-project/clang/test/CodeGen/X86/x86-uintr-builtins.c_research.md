# Research: sources/llvm-project/clang/test/CodeGen/X86/x86-uintr-builtins.c

Source group: `group-005736-0bcbeaec570c`
Grouped report: `Docs/researches/groups/group-005736-0bcbeaec570c_research.md`

## `sources/llvm-project/clang/test/CodeGen/X86/x86-uintr-builtins.c`
Purpose: Verify user-interrupt intrinsics map to the right LLVM intrinsics and preserve return typing. Important symbols/config: `_clui`, `_stui`, `_testui`, `_senduipi`; feature `+uintr`. Dependencies/integration: `<x86gprintrin.h>`; checks void/i8/i64 operand forms. Risks/study notes: only 64-bit tested, matching feature availability assumptions in this file.
