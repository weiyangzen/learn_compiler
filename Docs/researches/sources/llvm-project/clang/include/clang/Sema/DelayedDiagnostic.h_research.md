# Research: sources/llvm-project/clang/include/clang/Sema/DelayedDiagnostic.h

Source group: `group-004809-683868b96596`
Grouped report: `Docs/researches/groups/group-004809-683868b96596_research.md`

## `sources/llvm-project/clang/include/clang/Sema/DelayedDiagnostic.h`
- Purpose: infrastructure for diagnostics that must be recorded during parsing and emitted only after full declarator semantics are known.
- Important symbols: `sema::AccessedEntity` captures either member access or base-conversion access checks, including naming class, base object type, access specifier, and a lazily-built `PartialDiagnostic`. `DelayedDiagnostic` is a tagged union over `Availability`, `Access`, and `ForbiddenType`, with factory constructors and typed accessors. `DelayedDiagnosticPool` stores a stackable pool with optional parent chaining and steal/move support.
- Dependencies/configuration: depends on `DeclAccessPair`, `PartialDiagnostic`, `AvailabilityResult`, `QualType`, and `Sema`. Inclusion of `clang/Sema/Sema.h` means this header participates directly in semantic diagnostic plumbing, not just data definition.
- Integration role: parser/Sema code can queue diagnostics while parsing constructs whose validity depends on later context, especially access control and availability. `Sema::DelayedDiagnostics::add` appends into the current pool only when delayed-diagnostic mode is active.
- Risks: `DelayedDiagnostic` uses raw union storage and requires explicit `Destroy()`. Copying/moving pools without proper destruction would leak or double-destroy owned availability payloads or `AccessedEntity`. Accessors assume the correct `Kind` and assert otherwise.
- Study notes: `AccessedEntity` is the most semantically rich part here; it preserves enough context for later access diagnostics without needing to rerun lookup.
