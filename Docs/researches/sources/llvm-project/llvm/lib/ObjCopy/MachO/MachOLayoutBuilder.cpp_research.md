# Research: sources/llvm-project/llvm/lib/ObjCopy/MachO/MachOLayoutBuilder.cpp

Source group: `group-006365-e54099ea5cc3`
Grouped report: `Docs/researches/groups/group-006365-e54099ea5cc3_research.md`

## `sources/llvm-project/llvm/lib/ObjCopy/MachO/MachOLayoutBuilder.cpp`
- Purpose: recomputes Mach-O file layout after mutations, especially load-command sizes, section/segment offsets, relocation areas, symbol/string tables, `__LINKEDIT`, and optional code signature placement.
- Important symbols/config:
  - `computeSizeOfCmds`, `constructStringTable`, `updateSymbolIndexes`, `updateDySymTab`.
  - `layoutSegments` handles `MH_OBJECT` differently from linked images.
  - `layoutRelocations` places per-section relocation arrays.
  - `layoutTail` serializes the `__LINKEDIT` ordering: rebases, binds, exports, fixups, starts/data-in-code, symbol table, indirect symbols, strings, code-signature-related data.
- Dependencies/integration:
  - Consumes the mutable Mach-O `Object` model from `MachOObject.h`.
  - Feeds `MachOWriter` by normalizing all offsets/sizes before emission.
  - Uses `StringTableBuilder` kind selected from file type and 32/64-bit mode.
- ABI/binary-tooling details:
  - Special-cases `__LINKEDIT` and `__PAGEZERO`.
  - Code signature sizing must stay in sync with LLD’s `CodeSignatureSection`.
  - Updates many load commands in place (`LC_SYMTAB`, `LC_DYSYMTAB`, `LC_DYLD_INFO*`, `LC_DYLD_EXPORTS_TRIE`, `LC_CODE_SIGNATURE`, etc.).
- Risks:
  - Unsupported load commands in `layoutTail` hard-fail to avoid corrupt output.
  - Some shared-library cases are explicitly unsupported when certain `LC_DYSYMTAB` fields are nonzero.
  - Page-size-sensitive layout differs by file kind and architecture; mistakes here can invalidate binaries.
- Study notes:
  - The core conceptual split is segments first, relocations second, `__LINKEDIT` tail last.
  - `MH_OBJECT` layout is much simpler than executable/dylib layout; many offset rules branch on that.
