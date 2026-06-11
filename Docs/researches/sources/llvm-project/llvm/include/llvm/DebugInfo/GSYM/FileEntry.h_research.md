# Research: sources/llvm-project/llvm/include/llvm/DebugInfo/GSYM/FileEntry.h

Source group: `group-006186-24594d81ed08`
Grouped report: `Docs/researches/groups/group-006186-24594d81ed08_research.md`

## `sources/llvm-project/llvm/include/llvm/DebugInfo/GSYM/FileEntry.h`
Defines the compact GSYM file-table entry: separate string-table offsets for directory and basename. Important symbols are `FileEntry::{Dir,Base}`, `getEncodedSize`, equality operators, and the `DenseMapInfo<FileEntry>` specialization for uniquing/hash use. Dependencies are minimal (`Hashing`, `DenseMapInfo`, `GsymTypes`), and the integration role is storage deduplication for source file references in line/inline info. Risks/study notes: encoding size is version-sensitive through string-offset width, so all binary writers/readers must use the matching `StringOffsetSize`.
