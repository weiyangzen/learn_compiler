# Research: sources/llvm-project/llvm/lib/ExecutionEngine/RuntimeDyld/Targets/RuntimeDyldMachOI386.h

Source group: `group-006339-620cba4c5685`
Grouped report: `Docs/researches/groups/group-006339-620cba4c5685_research.md`

## `sources/llvm-project/llvm/lib/ExecutionEngine/RuntimeDyld/Targets/RuntimeDyldMachOI386.h`
- Purpose: Mach-O/i386 target implementation with vanilla, `SECTDIFF`, jump-table, and indirect-symbol-pointer support.
- Important symbols/configuration: `processRelocationRef`, `processSECTDIFFRelocation`, `populateJumpTable`, `finalizeSection`, `resolveRelocation`.
- Dependencies: `RuntimeDyldMachO`, Mach-O generic relocation enums, dysymtab/indirect symbol table support.
- Integration role: parses both normal and scattered i386 relocations, reconstructs `A - B + C` forms for sectdiff relocations, and populates synthetic jump-table stubs in `__jump_table`.
- Risks: no stub budget beyond section-specific synthetic jump entries (`getMaxStubSize() == 0`), so special sections do the heavy lifting. PC-relative adjustment comments indicate historical subtlety around external addends.
- Study notes: `populateJumpTable` demonstrates how Mach-O’s indirect symbol machinery feeds runtime relocation generation rather than direct relocation resolution.
