# Research: sources/llvm-project/clang/include/clang/Basic/FileManager.h

Source group: `group-004791-99863f8b26e3`
Grouped report: `Docs/researches/groups/group-004791-99863f8b26e3_research.md`

## `sources/llvm-project/clang/include/clang/Basic/FileManager.h`
- Purpose: declares Clang’s filesystem lookup/cache manager for real and virtual files/directories.
- Important symbols/configuration: caches include `UniqueRealDirs`, `UniqueRealFiles`, `SeenDirEntries`, `SeenFileEntries`, virtual entry vectors, bypass entries, canonical-name cache, stdin cache, stat-cache hook, and lookup statistics. Key APIs are `getDirectoryRef`, `getFileRef`, `getSTDIN`, `getVirtualFileRef`, `getBypassFile`, `getBufferForFile`, `getNoncachedStatValue`, path fixup/absolutization, canonical-name lookup, and stats export.
- Dependencies: built on LLVM VFS (`llvm::vfs::FileSystem`, `Status`, `File`), `FileEntry`/`DirectoryEntry`, `FileSystemOptions`, `FileSystemStatCache`, bump allocators, `Expected`, `ErrorOr`, and `UniqueID`.
- Integration role: central service used by preprocessor, source manager, module/PCH handling, and any path-based source acquisition. It normalizes relative paths via `WorkingDir`, uniques files by `UniqueID`, and mediates both real and virtual filesystem interactions.
- Risks: semantics are intentionally nuanced. `getFileRef` may return an external VFS name rather than the requested name; bypass files intentionally evade uniquing and can duplicate identities; canonical-name queries are flagged as expensive; cache-failure toggles affect negative caching behavior.
- Study notes: the internal model is three layers: real unique entries keyed by filesystem identity, seen-path caches keyed by spelling, and virtual/bypass overlays for special cases.
