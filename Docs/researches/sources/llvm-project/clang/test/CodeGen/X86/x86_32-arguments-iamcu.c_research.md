# Research: sources/llvm-project/clang/test/CodeGen/X86/x86_32-arguments-iamcu.c

Source group: `group-005736-0bcbeaec570c`
Grouped report: `Docs/researches/groups/group-005736-0bcbeaec570c_research.md`

## `sources/llvm-project/clang/test/CodeGen/X86/x86_32-arguments-iamcu.c`
Purpose: ABI signature coverage for Intel MCU i386 variant with soft-float. Important symbols/config: scalar functions, small/padded/large struct passing/return, varargs, and `long double` treated as `double`. Dependencies/integration: target `i386-pc-elfiamcu -mfloat-abi soft`; checks coercions like `i24`, `i64`, `sret`, and byval placement. Risks/study notes: demonstrates IAMCU-specific simplifications, especially `long double` ABI.
