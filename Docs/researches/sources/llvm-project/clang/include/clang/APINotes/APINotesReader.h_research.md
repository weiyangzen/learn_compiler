# Research: sources/llvm-project/clang/include/clang/APINotes/APINotesReader.h

Source group: `group-004761-3e51f2982bb0`
Grouped report: `Docs/researches/groups/group-004761-3e51f2982bb0_research.md`

## `sources/llvm-project/clang/include/clang/APINotes/APINotesReader.h`
Purpose: binary API Notes reader interface for querying externally stored annotations keyed by Objective-C/C/C++ entities and filtered by Swift version.

Important symbols/configuration:
- Class `clang::api_notes::APINotesReader` with pimpl `Implementation`.
- Factory: `Create(std::unique_ptr<llvm::MemoryBuffer>, llvm::VersionTuple) -> Expected<unique_ptr<APINotesReader>>`.
- Copy disabled; lifetime managed by `unique_ptr`.
- Nested template `VersionedInfo<T>` encapsulates all versioned results plus a selected entry for the desired Swift version. It exposes iteration, indexing, size, and selected-index inspection.
- Query surface covers:
  - Objective-C classes/protocols/properties/methods
  - fields
  - C++ methods
  - global variables/functions
  - enum constants
  - tags / typedefs / namespaces
  - lookup of context IDs for classes/protocols/tags/namespaces

Dependencies:
- `clang/APINotes/Types.h` for domain types like `ContextID`, `ContextInfo`, `ObjCMethodInfo`, etc.
- LLVM support: `Error`, `Expected`, `MemoryBuffer`, `VersionTuple`.
- Uses `std::optional` and `llvm::SmallVector`.

Integration role:
- Query engine behind `APINotesManager`; consumers ask semantic questions by name/context and receive version-aware metadata.
- Serves compiled API-notes binary format, separating storage/serialization from semantic application.

Risks:
- Name/context-based lookup means callers must provide the correct contextual identity; wrong context can yield silent misses.
- `VersionedInfo` can contain multiple applicable records plus a selected one, so callers must understand whether to use only `Selected` or inspect all versions.
- Constructor is private and error-producing, forcing factory creation; bindings or tests must respect the `Expected` path.

Study notes:
- `Types.h` is the missing schema backbone; this header reveals query shape but not payload contents.
- The API is read-only and intentionally fine-grained, suggesting the binary format is indexed for targeted lookup rather than full traversal.
