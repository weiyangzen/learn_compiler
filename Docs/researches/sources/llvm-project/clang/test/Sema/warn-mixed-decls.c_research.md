# Research: sources/llvm-project/clang/test/Sema/warn-mixed-decls.c

Source group: `group-006060-b3a6baba302d`
Grouped report: `Docs/researches/groups/group-006060-b3a6baba302d_research.md`

## `sources/llvm-project/clang/test/Sema/warn-mixed-decls.c`
Validates C89/C99/C11 behavior for declarations after statements under `-pedantic` or `-Wdeclaration-after-statement`. The same source is run under multiple language modes to ensure the warning text switches between “C99 extension” and “incompatible with standards before C99”. Integration role is standards-sensitive warning gating.
