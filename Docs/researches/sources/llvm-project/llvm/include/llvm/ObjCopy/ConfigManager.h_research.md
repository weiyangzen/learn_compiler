# Research: sources/llvm-project/llvm/include/llvm/ObjCopy/ConfigManager.h

Source group: `group-006223-605db496d27b`
Grouped report: `Docs/researches/groups/group-006223-605db496d27b_research.md`

## `sources/llvm-project/llvm/include/llvm/ObjCopy/ConfigManager.h`
Purpose: concrete `MultiFormatConfig` implementation holding all per-format configs plus common config. Important symbols: `ConfigManager` inheritance from `MultiFormatConfig`, getters returning `Expected<const ...&>`, and stored `Common`, `ELF`, `COFF`, `MachO`, `Wasm`, `XCOFF`, `DXContainer`. Dependencies: every per-format config header and `MultiFormatConfig`. Integration role: top-level container passed into generic objcopy APIs, enabling runtime dispatch to the relevant sub-config. Risks/study notes: unsupported-option reporting is delegated to getter implementations, not visible here.
