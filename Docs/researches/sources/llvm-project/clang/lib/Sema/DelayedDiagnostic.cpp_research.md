# Research: sources/llvm-project/clang/lib/Sema/DelayedDiagnostic.cpp

Source group: `group-004961-08c333253c4a`
Grouped report: `Docs/researches/groups/group-004961-08c333253c4a_research.md`

## `sources/llvm-project/clang/lib/Sema/DelayedDiagnostic.cpp`
- Purpose: storage and cleanup for deferred declarator diagnostics, especially availability diagnostics that cannot be emitted immediately during parsing/sema.
- Important symbols: `DelayedDiagnostic::makeAvailability` snapshots availability result, referring/offending declarations, optional ObjC metadata, copied message bytes, and copied selector locations; `Destroy` releases variant-owned resources or calls the `AccessedEntity` destructor.
- Dependencies/configuration: depends on `clang/Sema/DelayedDiagnostic.h`, `AvailabilityResult`, `NamedDecl`, Objective-C decl types, and raw heap allocation via `new[]` / `delete[]`.
- Integration role: acts as a small tagged-union payload for delayed emission elsewhere in Sema, preserving enough source and declaration context to diagnose later.
- Risks/study notes: ownership is manual and asymmetric; message data is copied without a trailing NUL and tracked by length, so consumers must respect `MessageLen`; `Destroy` must match the active `Kind` exactly. Study the header layout and where these objects are copied/moved to verify lifetime safety.
