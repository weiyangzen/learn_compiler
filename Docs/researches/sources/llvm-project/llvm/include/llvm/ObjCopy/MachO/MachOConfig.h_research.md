# Research: sources/llvm-project/llvm/include/llvm/ObjCopy/MachO/MachOConfig.h

Source group: `group-006223-605db496d27b`
Grouped report: `Docs/researches/groups/group-006223-605db496d27b_research.md`

## `sources/llvm-project/llvm/include/llvm/ObjCopy/MachO/MachOConfig.h`
Purpose: Mach-O-specific config for install-name-tool and strip-like operations. Important symbols: rpath add/prepend/update/remove collections, install-name rewrites, optional `SharedLibId`, removable empty segments, and booleans `StripSwiftSymbols`, `KeepUndefined`, `RemoveAllRpaths`. Dependencies: `DenseMap`, `DenseSet`, `StringRef`, `optional`, `vector`. Integration role: supplies Mach-O backend with mutation directives not shared by ELF/COFF. Risks/study notes: several options operate on string-keyed maps/sets; conflicting updates are possible but policy is not visible here.
