# Research: sources/llvm-project/llvm/lib/ExecutionEngine/Orc/MachO.cpp

Source group: `group-006336-c53b5633a1e4`
Grouped report: `Docs/researches/groups/group-006336-c53b5633a1e4_research.md`

## `sources/llvm-project/llvm/lib/ExecutionEngine/Orc/MachO.cpp`
- Purpose: Mach-O format utilities for validating relocatable objects, extracting slices from universal binaries, force-loading archive members, and reading dylib/TAPI symbol interfaces.
- Important symbols/config: `checkMachORelocatableObject`, `loadMachORelocatableObject`, `loadLinkableSliceFromMachOUniversalBinary`, `getMachOSliceRangeForTriple`, `ForceLoadMachOArchiveMembers`, `standardMachOFallbackArchs`, `getDylibInterface`.
- Dependencies: Mach-O binary headers, `object::MachOUniversalBinary`, `object::MachOObjectFile`, `object::TapiUniversal`, archive/object abstractions, and ORC library generators/layers.
- Integration role: provides the Mach-O-specific half of ORC’s object/archive loading and platform library introspection, including multi-arch slice selection and ObjC/Swift-aware archive member filtering.
- Risks: compatibility checks mainly compare architecture and object type, not broader ABI constraints; universal binary fallback matching depends on CPU type/subtype selection policy; ObjC-only archive loading relies on section-name heuristics.
- Study notes: the archive-member predicate is worth studying if you need Apple runtime behavior; the dylib/TAPI interface functions are symbol-surface extraction helpers, not linkers.
