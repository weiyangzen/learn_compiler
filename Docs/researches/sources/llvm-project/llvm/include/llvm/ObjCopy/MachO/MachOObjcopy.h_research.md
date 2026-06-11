# Research: sources/llvm-project/llvm/include/llvm/ObjCopy/MachO/MachOObjcopy.h

Source group: `group-006223-605db496d27b`
Grouped report: `Docs/researches/groups/group-006223-605db496d27b_research.md`

## `sources/llvm-project/llvm/include/llvm/ObjCopy/MachO/MachOObjcopy.h`
Purpose: declares Mach-O backend entry points for both single-arch objects and universal binaries. Important symbols: `executeObjcopyOnBinary` and `executeObjcopyOnMachOUniversalBinary`. Dependencies: `Compiler.h`, forward declarations including `MultiFormatConfig`. Integration role: generic objcopy code can dispatch either direct Mach-O objects or multi-arch containers through these APIs. Risks/study notes: universal-binary path takes full `MultiFormatConfig`, implying per-slice config resolution likely happens below this layer.
