# Research: sources/llvm-project/clang/include/clang/Edit/FileOffset.h

Source group: `group-004801-f2a51d5cbbeb`
Grouped report: `Docs/researches/groups/group-004801-f2a51d5cbbeb_research.md`

## `sources/llvm-project/clang/include/clang/Edit/FileOffset.h`
Purpose: small value type representing a file identity plus byte offset, used as the normalization key for edits.

Important symbols/configuration:
- Stores `FileID FID` and `unsigned Offs`.
- `getWithOffset` derives shifted offsets without mutating the original.
- Comparison operators are defined via `std::tie(FID, Offs)`.

Dependencies:
- Depends only on Clang `FileID`/`SourceLocation` support.

Integration role:
- Serves as the ordering and lookup key in `EditedSource` and the normalized coordinate system in `Commit::Edit`.

Risks:
- Uses raw `unsigned` offsets; arithmetic overflow is not guarded here.
- Ordering semantics assume `FileID` ordering is suitable for cross-file map ordering.

Study notes:
- This is intentionally tiny but central: most edit APIs eventually collapse source locations into this type.
