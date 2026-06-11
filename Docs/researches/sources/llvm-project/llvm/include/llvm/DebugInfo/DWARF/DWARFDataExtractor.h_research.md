# Research: sources/llvm-project/llvm/include/llvm/DebugInfo/DWARF/DWARFDataExtractor.h

Source group: `group-006185-d586c86324da`
Grouped report: `Docs/researches/groups/group-006185-d586c86324da_research.md`

## `sources/llvm-project/llvm/include/llvm/DebugInfo/DWARF/DWARFDataExtractor.h`
- Purpose: extends low-level extraction with section-aware relocation resolution, so DWARF consumers read logical values without eagerly rewriting section contents.
- Important symbols/config: stores `const DWARFObject *Obj` and `const DWARFSection *Section`; `getRelocatedValueImpl` optionally returns a section index and applies up to two relocations through `object::resolveRelocation`.
- Dependencies/integration/risk: sits between generic `DWARFDataExtractorBase` and every parser needing relocated addresses; correctness depends on `DWARFObject::find` and relocation metadata, so malformed or missing reloc info can silently fall back to raw bytes.
