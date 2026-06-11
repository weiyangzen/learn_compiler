# Research: sources/llvm-project/clang/test/Driver/via-file-asm.c

Source group: `group-005820-c027e19d7699`
Grouped report: `Docs/researches/groups/group-005820-c027e19d7699_research.md`

## `sources/llvm-project/clang/test/Driver/via-file-asm.c`
Validates `-via-file-asm`: with integrated assembler it should emit assembly to a temp file and then invoke `-cc1as` on that file; with `-no-integrated-as` it must not force IAS. This touches the phase graph between compilation and assembly.
