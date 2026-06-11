# Research: sources/llvm-project/clang/test/Driver/mingw-auto-import.c

Source group: `group-005812-93a5a337b132`
Grouped report: `Docs/researches/groups/group-005812-93a5a337b132_research.md`

## `sources/llvm-project/clang/test/Driver/mingw-auto-import.c`
Purpose: verifies MinGW auto-import defaults and the effect of `-fno-auto-import`. By default, no explicit cc1 or linker flags are added; with `-fno-auto-import`, the driver passes `-fno-auto-import` to cc1 and `--disable-auto-import` to the linker. Integration role: keeps MinGW import semantics stable. Risk: default-vs-explicit distinction is subtle and easy to regress.
