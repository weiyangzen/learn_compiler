# Research: sources/llvm-project/llvm/include/llvm/TextAPI/PackedVersion.h

Source group: `group-006243-71d4991b28f5`
Grouped report: `Docs/researches/groups/group-006243-71d4991b28f5_research.md`

## `sources/llvm-project/llvm/include/llvm/TextAPI/PackedVersion.h`
Purpose: wrapper for Mach-O packed version encoding. Important symbols: constructors from raw `uint32_t`, components, or `VersionTuple`; accessors `getMajor/Minor/Subminor`; parsers `parse32` and `parse64`; string conversion and `print`. Dependencies: `VersionTuple`, `StringRef`, `raw_ostream`. Integration role: version transport type for binary attrs and interface metadata. Risks/study notes: packed layout is `major<<16 | minor<<8 | subminor`; header alone shows truncation to 8-bit minor/subminor fields, so callers should expect loss/validation when converting larger tuples.
