# Research: sources/llvm-project/llvm/include/llvm/ObjCopy/CommonConfig.h

Source group: `group-006223-605db496d27b`
Grouped report: `Docs/researches/groups/group-006223-605db496d27b_research.md`

## `sources/llvm-project/llvm/include/llvm/ObjCopy/CommonConfig.h`
Purpose: central, format-agnostic configuration model for objcopy/strip. Important symbols: `FileFormat`, `MachineInfo`, section/symbol flag enums, `NameOrPattern`, `NameMatcher`, address-update structs, `NewSymbolInfo`, `NewSectionInfo`, and the large `CommonConfig` struct holding all CLI-derived options. Dependencies: many ADT helpers, `ELFTypes`, compression, regex/glob, memory buffers, `optional`. Integration role: shared config substrate consumed by all format-specific objcopy backends and by `ConfigManager`. Risks/study notes: matching semantics are nuanced (`Literal/Wildcard/Regex`, positive and negative patterns); errors may be deferred through `ErrorCallback`, so callers must propagate or emit them consistently.
