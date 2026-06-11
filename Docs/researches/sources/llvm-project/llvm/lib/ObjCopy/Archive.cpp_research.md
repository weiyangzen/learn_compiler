# Research: sources/llvm-project/llvm/lib/ObjCopy/Archive.cpp

Source group: `group-006364-e5544c64c505`
Grouped report: `Docs/researches/groups/group-006364-e5544c64c505_research.md`

## `sources/llvm-project/llvm/lib/ObjCopy/Archive.cpp`
- Purpose: applies objcopy transformations to each archive member and rewrites regular or thin archives.
- Important symbols: `createNewArchiveMembers`, internal `deepWriteArchive`, `executeObjcopyOnArchive`.
- Dependencies/integration: uses `MultiFormatConfig`, `executeObjcopyOnBinary`, `NewArchiveMember`, `writeArchive`, and `FileOutputBuffer` for thin-member materialization.
- Risks/study notes: errors are wrapped with archive/member context. For thin archives, member buffers are both kept in memory and then written back to disk paths named by `MemberName`.
