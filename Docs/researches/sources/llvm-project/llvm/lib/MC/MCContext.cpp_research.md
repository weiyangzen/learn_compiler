# Research: sources/llvm-project/llvm/lib/MC/MCContext.cpp

Source group: `group-006356-7faeb641402f`
Grouped report: `Docs/researches/groups/group-006356-7faeb641402f_research.md`

## `sources/llvm-project/llvm/lib/MC/MCContext.cpp`
- Purpose: global MC allocation/state hub. It owns target environment selection, allocators, symbol/section uniquing, temp/local symbol creation, DWARF/CodeView context state, path remapping, inline source manager, and diagnostic routing.
- Dependencies/integration: almost every MC subsystem depends on `MCContext` for object-format-specific symbol/section factories (`getELFSection`, `getCOFFSection`, `getWasmSection`, `getXCOFFSection`, etc.), symbol parsing/renaming, and debug bookkeeping. It bridges `MCAsmInfo` policy into concrete symbol/section creation.
- Risks/study notes: many invariants live here: XCOFF renaming for invalid symbol names, COFF COMDAT redefinition checks, ELF section uniquing keys, temp-label naming mode, and reset-time allocator destruction. This is the best file to study ownership/lifetime and object-format dispatch in the MC layer.
