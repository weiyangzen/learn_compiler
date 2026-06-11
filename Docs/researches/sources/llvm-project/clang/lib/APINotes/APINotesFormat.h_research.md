# Research: sources/llvm-project/clang/lib/APINotes/APINotesFormat.h

Source group: `group-004818-1edfd6f72e5c`
Grouped report: `Docs/researches/groups/group-004818-1edfd6f72e5c_research.md`

## `sources/llvm-project/clang/lib/APINotes/APINotesFormat.h`
- Purpose: binary format definition for serialized API notes files.
- Important symbols/config: `API_NOTES_SIGNATURE`, `VERSION_MAJOR`, `VERSION_MINOR = 40`, block IDs (`CONTROL_BLOCK_ID`, `IDENTIFIER_BLOCK_ID`, etc.), record layouts using `llvm::BCRecordLayout`, stored-key structs (`StoredObjCSelector`, `ContextTableKey`, `SingleDeclTableKey`), and `DenseMapInfo` specializations.
- Dependencies: `clang/APINotes/Types.h`, LLVM bitcode convenience APIs, `PointerEmbeddedInt`, hashing/DenseMap.
- Integration role: ABI-critical contract between API notes compiler/writer and reader.
- Risks/study notes: comments explicitly require block IDs to never be renumbered without major-version bump; even minor format changes must increment `VERSION_MINOR`. DenseMap empty/tombstone encodings are part of in-memory lookup correctness, not on-disk format.
