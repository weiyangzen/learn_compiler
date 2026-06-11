# Research: sources/llvm-project/clang/include/clang/Basic/PartialDiagnostic.h

Source group: `group-004792-9dcd89835d6b`
Grouped report: `Docs/researches/groups/group-004792-9dcd89835d6b_research.md`

## `sources/llvm-project/clang/include/clang/Basic/PartialDiagnostic.h`
- Lightweight, copyable/movable “diagnostic closure” that stores a diagnostic ID plus deferred arguments/ranges/fix-its.
- Important symbols:
  - `PartialDiagnostic` inherits `StreamingDiagnostic`.
  - Constructors from ID+allocator and from `Diagnostic`.
  - `operator<<` forwards deferred arguments into storage.
  - `Emit`, `EmitToString`, `Reset`, `swap`, `getDiagID`, `getStringArg`.
  - `using PartialDiagnosticAt = std::pair<SourceLocation, PartialDiagnostic>`.
- Dependencies/configuration:
  - Depends on `Diagnostic`, `DiagnosticBuilder`, `SourceLocation`, and `DiagStorageAllocator`.
- Integration role:
  - Lets Sema and other layers store or forward diagnostics before attaching them to an actual emission site.
- Risks:
  - Comment explicitly notes Sema assumes location-invariant, memcpy-safe behavior.
  - Storage ownership is subtle across copy/move constructors and custom storage constructor.
- Study notes:
  - `EmitToString` is useful for understanding formatting flow: report, stream args, format, clear builder.
