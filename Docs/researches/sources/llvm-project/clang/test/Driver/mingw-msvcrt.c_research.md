# Research: sources/llvm-project/clang/test/Driver/mingw-msvcrt.c

Source group: `group-005812-93a5a337b132`
Grouped report: `Docs/researches/groups/group-005812-93a5a337b132_research.md`

## `sources/llvm-project/clang/test/Driver/mingw-msvcrt.c`
Purpose: checks how explicit CRT library requests (`-lmsvcr120`, `-lucrtbase`, `-lucrt`, `-lcrtdll`) affect MinGW link library ordering relative to default `-lmingwex`, `-ladvapi32`, and `-lmsvcrt`. Integration role: documents CRT selection via ordinary `-l` inputs rather than dedicated flags. Risk: order matters for Windows link resolution.
