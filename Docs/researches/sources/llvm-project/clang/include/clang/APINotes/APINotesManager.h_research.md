# Research: sources/llvm-project/clang/include/clang/APINotes/APINotesManager.h

Source group: `group-004761-3e51f2982bb0`
Grouped report: `Docs/researches/groups/group-004761-3e51f2982bb0_research.md`

## `sources/llvm-project/clang/include/clang/APINotes/APINotesManager.h`
Purpose: C++ manager for discovering, loading, caching, and selecting API Notes readers that apply external annotations to declarations.

Important symbols/configuration:
- Class `clang::api_notes::APINotesManager`.
- Key state:
  - `SourceManager &SM`
  - `ImplicitAPINotes`
  - `VersionIndependentSwift`
  - `llvm::VersionTuple SwiftVersion`
  - `CurrentModuleReaders[2]` split by `ReaderKind { Public, Private }`
  - `Readers` cache: maps header directories to either a loaded `APINotesReader*` or redirected directory via `llvm::PointerUnion`.
- Key private helpers:
  - `loadAPINotes(FileEntryRef/StringRef)`
  - `loadAPINotes(const DirectoryEntry*, FileEntryRef)`
  - `findAPINotesFile(...)`
  - `loadFrameworkAPINotes(...)`
- Public workflow:
  - construction from `SourceManager` and `LangOptions`
  - `setSwiftVersion`
  - load current-module notes from filesystem or compiled buffers
  - enumerate current module readers
  - `findAPINotes(SourceLocation)` to locate applicable readers
  - `captureVersionIndependentSwift()`

Dependencies:
- Clang frontend/file system abstractions: `SourceLocation`, `SourceManager`, `Module`, `DirectoryEntry`, `FileEntry`, `LangOptions`.
- LLVM ADTs: `ArrayRef`, `DenseMap`, `PointerUnion`, `StringRef`, `VersionTuple`.
- Depends on `APINotesReader`.

Integration role:
- Bridge between frontend source locations/modules and the lower-level binary/source API notes readers.
- Handles module-scoped public/private note separation and directory-based lookup/caching.

Risks:
- Raw pointer storage for readers (`CurrentModuleReaders`, cached `APINotesReader*`) means ownership is non-obvious in the interface; implementation discipline matters.
- Public/private invariant is asserted: private reader requires public reader.
- Search/load behavior depends on framework vs library path conventions; path resolution bugs would silently change annotation coverage.
- Swift-version and “version-independent” behavior affect semantic application of notes, so configuration mismatches can alter exposed attributes without source changes.

Study notes:
- This header shows policy and caching, not annotation schema. Read it together with `APINotesReader.h` and `APINotesOptions.h`.
- `findAPINotes(SourceLocation)` appears to be the operational entry point from semantic analysis.
