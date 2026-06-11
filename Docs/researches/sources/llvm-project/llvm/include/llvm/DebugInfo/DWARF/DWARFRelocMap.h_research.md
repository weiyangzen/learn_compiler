# Research: sources/llvm-project/llvm/include/llvm/DebugInfo/DWARF/DWARFRelocMap.h

Source group: `group-006185-d586c86324da`
Grouped report: `Docs/researches/groups/group-006185-d586c86324da_research.md`

## `sources/llvm-project/llvm/include/llvm/DebugInfo/DWARF/DWARFRelocMap.h`
- Purpose: defines the side-table representation for deferred DWARF relocations.
- Important symbols/config: `RelocAddrEntry` stores section index, one or two relocations, symbol values, and a resolver; `RelocAddrMap` is a `DenseMap<uint64_t, RelocAddrEntry>` keyed by section offset.
- Dependencies/integration/risk: consumed by `DWARFObject::find` and `DWARFDataExtractor`; the design avoids copying/patching whole debug sections, but dual-relocation support means some addresses require composed relocation logic.
