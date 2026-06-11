# Research: sources/llvm-project/llvm/include/llvm/Object/GOFFObjectFile.h

Source group: `group-006224-f8d5e382f2b5`
Grouped report: `Docs/researches/groups/group-006224-f8d5e382f2b5_research.md`

## `sources/llvm-project/llvm/include/llvm/Object/GOFFObjectFile.h`
- Purpose: LLVM `ObjectFile` implementation for GOFF/SystemZ objects.
- Important symbols: `GOFFObjectFile` stores indexed ESD pointers, text records, cached decoded ESD names, synthetic section list/data cache, and implements symbol/section queries; `GOFFSymbolRef` adds GOFF-specific convenience wrappers around symbol flags/type/size.
- Dependencies: layered on `GOFF.h`/`BinaryFormat/GOFF.h`, plus generic `ObjectFile`, EBCDIC conversion, `Triple`, `SubtargetFeatures`.
- Integration role: exposes GOFF objects through the same `ObjectFile` API used by other LLVM consumers, while keeping GOFF-specific caching/state private.
- Risks: relocation support is effectively stubbed out here (`section_rel_begin/end` return empty/self, relocation query methods return zero/defaults), so consumers expecting rich relocation info will not get it from this interface; section representation uses custom `DataRefImpl` conventions `(EDID,PRID)` that are format-specific and undocumented outside comments.
- Study notes: focus on how ESD/TXT records are reassembled into sections and symbols; also note the explicit SystemZ arch identity and always-64-bit reporting.
