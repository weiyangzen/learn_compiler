# Research: sources/llvm-project/clang/test/CodeGen/X86/x86_32-fpcc-struct-return.c

Source group: `group-005736-0bcbeaec570c`
Grouped report: `Docs/researches/groups/group-005736-0bcbeaec570c_research.md`

## `sources/llvm-project/clang/test/CodeGen/X86/x86_32-fpcc-struct-return.c`
Purpose: Compare `-fpcc-struct-return` vs `-freg-struct-return` across Darwin/Linux/Win32 i386. Important symbols/config: `Big`, `Small`, `Short`, `ZeroSized`, functions `returnBig/Small/Short/Zero`. Dependencies/integration: checks whether small structs return directly as integers or via hidden sret/void form depending on option/default. Risks/study notes: compact reference for historical i386 struct-return ABI switches.
