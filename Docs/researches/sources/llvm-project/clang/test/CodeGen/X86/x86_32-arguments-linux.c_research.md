# Research: sources/llvm-project/clang/test/CodeGen/X86/x86_32-arguments-linux.c

Source group: `group-005736-0bcbeaec570c`
Grouped report: `Docs/researches/groups/group-005736-0bcbeaec570c_research.md`

## `sources/llvm-project/clang/test/CodeGen/X86/x86_32-arguments-linux.c`
Purpose: Linux i386 counterpart to the mixed vector/byval varargs ABI case. Important symbols/config: `f56` and helper `f56_0`, vector typedef matrix from 8 to 32 bytes. Dependencies/integration: checks that vector arguments and struct wrappers are passed with Linux-specific alignments, notably `<1 x double>` and `<2 x double>` register forms with byval wrappers aligned to 4. Risks/study notes: narrow slice, but useful contrast with Darwin’s 16-byte alignments for similar cases.
