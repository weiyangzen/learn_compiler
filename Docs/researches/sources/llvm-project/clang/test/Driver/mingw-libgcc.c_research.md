# Research: sources/llvm-project/clang/test/Driver/mingw-libgcc.c

Source group: `group-005812-93a5a337b132`
Grouped report: `Docs/researches/groups/group-005812-93a5a337b132_research.md`

## `sources/llvm-project/clang/test/Driver/mingw-libgcc.c`
Purpose: checks MinGW libgcc linkage policy across C vs C++, static vs shared, and `-static-libgcc`. It distinguishes static `-lgcc -lgcc_eh` from dynamic `-lgcc_s -lgcc`, and also tracks `-Bstatic`/`-Bdynamic` placement. Integration role: validates runtime library selection at link time. Study note: this is based on known GCC/MinGW behavior and encodes compatibility expectations.
