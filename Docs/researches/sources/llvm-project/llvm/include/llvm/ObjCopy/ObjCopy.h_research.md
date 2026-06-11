# Research: sources/llvm-project/llvm/include/llvm/ObjCopy/ObjCopy.h

Source group: `group-006223-605db496d27b`
Grouped report: `Docs/researches/groups/group-006223-605db496d27b_research.md`

## `sources/llvm-project/llvm/include/llvm/ObjCopy/ObjCopy.h`
Purpose: generic objcopy entry points for archives and single binaries. Important symbols: `executeObjcopyOnArchive` and `executeObjcopyOnBinary`. Dependencies: `Compiler.h`, `Error.h`, forward declarations for `Archive`, `Binary`, `raw_ostream`, and `MultiFormatConfig`. Integration role: top-level library surface that performs format dispatch and archive-member application. Risks/study notes: archive handling is separate from binary handling, so format-specific backends likely do not directly own archive traversal.
