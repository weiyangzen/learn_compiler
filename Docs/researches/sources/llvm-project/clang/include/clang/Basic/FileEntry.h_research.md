# Research: sources/llvm-project/clang/include/clang/Basic/FileEntry.h

Source group: `group-004791-99863f8b26e3`
Grouped report: `Docs/researches/groups/group-004791-99863f8b26e3_research.md`

## `sources/llvm-project/clang/include/clang/Basic/FileEntry.h`
- Purpose: declares `FileEntry`, `FileEntryRef`, and optional/container support for cached file identities in `FileManager`.
- Important symbols: `FileEntryRef` preserves accessed name plus underlying `FileEntry`; `MapValue` can store either a `FileEntry*` or redirect to another `MapEntry` for VFS external-name forwarding; accessors expose size, UID, modtime, unique ID, directory, special-file flags, and `closeFile()`. `FileEntry` stores real path, metadata, optional owned `vfs::File`, and cached `MemoryBuffer`.
- Dependencies: depends on `DirectoryEntryRef`, LLVM `PointerUnion`, `StringMap`, `UniqueID`, `MemoryBuffer`, and `CustomizableOptional`; optional and dense-map specializations mirror the directory design.
- Integration role: core bridge between logical filenames, VFS redirecting names, uniqued file identity, and cached file/buffer state. `updateFileEntryBufferSize` shows direct cooperation with z/OS encoding conversion logic.
- Risks: equality/hash use underlying `FileEntry`, while `isSameRef` uses lookup spelling; redirect chains in `getBaseMapEntry()` must remain acyclic and valid. Pointer-tagged special keys/optional-none state make misuse in raw pointer contexts dangerous.
- Study notes: this is one of the main “path spelling versus file identity” abstractions in Clang’s filesystem layer.
