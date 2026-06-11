# Research: sources/llvm-project/clang/test/Driver/mips-abicalls-error.c

Source group: `group-005812-93a5a337b132`
Grouped report: `Docs/researches/groups/group-005812-93a5a337b132_research.md`

## `sources/llvm-project/clang/test/Driver/mips-abicalls-error.c`
Purpose: negative test that PIC on MIPS requires `-mabicalls`; `-fPIC -mno-abicalls` is rejected. Integration role: enforces a core MIPS ABI rule before assembler/linker stages. Study note: this is a minimal, exact diagnostic test.
