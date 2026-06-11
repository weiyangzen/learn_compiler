# Research: sources/llvm-project/clang/test/Sema/attr-weak.c

Source group: `group-006050-66f91380c3d0`
Grouped report: `Docs/researches/groups/group-006050-66f91380c3d0_research.md`

## `sources/llvm-project/clang/test/Sema/attr-weak.c`
Purpose: checks `weak` and `weak_import` applicability and linkage constraints. Important symbols include extern vs definition placement (`f0/g0/g1/g2/g3/g4/g5`), invalid struct targets, internal-linkage rejection (`f`, `x`, `pr14946_*`), and retroactive weak_import on already-defined globals (`C`, `C2`). Integration role: keeps ELF/Mach-O weak linkage attributes from attaching to impossible linkage states.
