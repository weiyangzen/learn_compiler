# Research: sources/llvm-project/clang/test/Sema/MicrosoftCompatibility-x86.c

Source group: `group-006041-20cea94e63dc`
Grouped report: `Docs/researches/groups/group-006041-20cea94e63dc_research.md`

## `sources/llvm-project/clang/test/Sema/MicrosoftCompatibility-x86.c`
Purpose: inverse of the x64 case on 32-bit x86. Important symbols are prior `__stdcall f` and later `__cdecl f` definition. Role: checks that mismatched calling conventions remain semantically distinct on x86 and diagnose on redeclaration.
