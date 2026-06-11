# Research: sources/llvm-project/llvm/lib/ObjCopy/ConfigManager.cpp

Source group: `group-006364-e5544c64c505`
Grouped report: `Docs/researches/groups/group-006364-e5544c64c505_research.md`

## `sources/llvm-project/llvm/lib/ObjCopy/ConfigManager.cpp`
- Purpose: validates shared/common objcopy options against each object-file format and returns the format-specific config view.
- Important symbols: `getELFConfig`, `getCOFFConfig`, `getMachOConfig`, `getWasmConfig`, `getXCOFFConfig`, `getDXContainerConfig`.
- Dependencies/integration: relies on `Common`, `ELF`, `COFF`, `MachO`, `Wasm`, `XCOFF`, and `DXContainer` config members and emits `invalid_argument` errors for unsupported flags.
- Risks/study notes: this is the main format-gating policy. Unsupported-option sets are hard-coded and easy to drift if new flags are added elsewhere.
