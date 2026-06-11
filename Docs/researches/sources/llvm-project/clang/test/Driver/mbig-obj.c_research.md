# Research: sources/llvm-project/clang/test/Driver/mbig-obj.c

Source group: `group-005812-93a5a337b132`
Grouped report: `Docs/researches/groups/group-005812-93a5a337b132_research.md`

## `sources/llvm-project/clang/test/Driver/mbig-obj.c`
Purpose: checks that assembler option `-mbig-obj` is accepted for Windows x86_64 and rejected on Linux, whether passed via `-Wa,` or `-Xassembler`. Integration role: preserves platform gating of COFF-specific assembler features. Study note: success is validated indirectly by absence of an “unused argument” warning.
