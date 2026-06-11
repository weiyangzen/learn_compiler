# Research: sources/llvm-project/clang/include/clang/Basic/DirectoryEntry.h

Source group: `group-004791-99863f8b26e3`
Grouped report: `Docs/researches/groups/group-004791-99863f8b26e3_research.md`

## `sources/llvm-project/clang/include/clang/Basic/DirectoryEntry.h`
- Purpose: declares `DirectoryEntry` and `DirectoryEntryRef`, Clang’s cached directory identity/reference layer used by `FileManager`.
- Important symbols: `DirectoryEntry` is an opaque friend-owned node; `DirectoryEntryRef` wraps a `StringMapEntry<ErrorOr<DirectoryEntry &>>`, preserves the accessed name via `getName()`, exposes canonical underlying identity via `getDirEntry()`, and supports pointer-like/dense-map use.
- Dependencies: depends on `CustomizableOptional`, LLVM `StringMap`, `DenseMapInfo`, hashing, `ErrorOr`; customized optional storage lives in `FileMgr::MapEntryOptionalStorage`.
- Integration role: separates “how the client spelled the path” from “which directory object it resolved to”, enabling caching, lookup identity, `OptionalDirectoryEntryRef`, and zero-overhead map-friendly storage.
- Risks: equality semantics are subtle. `isSameRef` compares the exact lookup entry/spelling, while hashing compares underlying `DirectoryEntry`; clients must choose intentionally. Special DenseMap keys and optional-none state are encoded in the pointer and must not leak into normal use.
- Study notes: this header is mostly about compact value semantics and container interoperability, not filesystem logic; actual population is in `FileManager`.
