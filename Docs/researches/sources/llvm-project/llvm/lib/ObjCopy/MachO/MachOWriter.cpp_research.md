# Research: sources/llvm-project/llvm/lib/ObjCopy/MachO/MachOWriter.cpp

Source group: `group-006366-30fd8b5bf9fc`
Grouped report: `Docs/researches/groups/group-006366-30fd8b5bf9fc_research.md`

## `sources/llvm-project/llvm/lib/ObjCopy/MachO/MachOWriter.cpp`
- Purpose: serializes the mutable Mach-O `Object` back to bytes, including headers, sections, tables, dyld info, and regenerated code signatures.
- Important symbols: `totalSize()` finds the output extent from load commands/sections/linkedit records; `writeLoadCommands()` mirrors `MachO.def`-based command copying; `writeSections()` rewrites content and relocations, re-encoding symbol/section references; `writeCodeSignatureData()` rebuilds an ad hoc SHA-256 code signature blob and hashes the already-written image; `writeTail()` orders tail-region emitters by file offset.
- Dependencies/integration: relies on `MachOLayoutBuilder` to assign offsets and string-table state, `WritableMemoryBuffer` as staging storage, `SHA256`, Mach-O endian swap helpers, and `raw_ostream` for final emission.
- Risks/study notes: correctness depends on `finalize()/layout()` being run first; many invariants are `assert`-based (sizes, offsets, command sizes); section writer does not write 64-bit `reserved3` in `writeSectionInLoadCommand`, so compatibility depends on `StructType`/caller expectations elsewhere; code-signature regeneration must stay in sync with LLD behavior and is host-special-cased with `msync` on Apple.
