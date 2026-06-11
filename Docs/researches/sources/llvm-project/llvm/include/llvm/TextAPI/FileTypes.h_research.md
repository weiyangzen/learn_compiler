# Research: sources/llvm-project/llvm/include/llvm/TextAPI/FileTypes.h

Source group: `group-006243-71d4991b28f5`
Grouped report: `Docs/researches/groups/group-006243-71d4991b28f5_research.md`

## `sources/llvm-project/llvm/include/llvm/TextAPI/FileTypes.h`
Purpose: bitmask enum describing Mach-O and `.tbd` file kinds representable by TextAPI. Important symbols: `FileType` values `MachO_*`, `TBD_V1..V5`, `All`, plus `LLVM_MARK_AS_BITMASK_ENUM`. Dependencies: `llvm/ADT/BitmaskEnum.h`. Integration role: shared format discriminator for readers, writers, and interface objects. Risks/study notes: enum is open to combined bitmask usage, so callers must distinguish “single concrete kind” from “set of acceptable kinds”.
