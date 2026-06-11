# Research: sources/llvm-project/clang/lib/Sema/MultiplexExternalSemaSource.cpp

Source group: `group-004962-3c36e73913d4`
Grouped report: `Docs/researches/groups/group-004962-3c36e73913d4_research.md`

## `sources/llvm-project/clang/lib/Sema/MultiplexExternalSemaSource.cpp`

- Purpose: implements a fan-out/fan-in adapter over multiple `ExternalSemaSource` instances, so Sema/AST queries can be serviced by several backing sources.
- Core symbol: `MultiplexExternalSemaSource::Sources`, populated by the two-source constructor and `AddSource`.
- Dispatch patterns:
  - First-hit lookup for singular objects: `GetExternalDecl`, `GetExternalSelector`, `GetExternalDeclStmt`, `GetExternalCXXBaseSpecifiers`, `GetExternalCXXCtorInitializers`, `getModule`, `CorrectTypo`, `MaybeDiagnoseMissingCompleteType`, `layoutRecordType`.
  - Broadcast to all sources for side effects or cache completion: `CompleteRedeclChain`, `CompleteType`, `ReadComments`, `StartedDeserializing`, `InitializeSema`, `ForgetSema`, `AssignedLambdaNumbering`, etc.
  - Aggregate/append behavior for collections: `FindExternalVisibleDeclsByName`, `LoadExternalSpecializations`, lexical/file-region decl reads, namespace/selector/vtable/template queues, weak identifiers, late-parsed templates, and similar.
- Important semantics:
  - `hasExternalDefinitions` returns the first non-hazy answer, otherwise `EK_ReplyHazy`.
  - `LookupUnqualified` lets every source mutate the same `LookupResult`, then reports `!R.empty()`.
  - `GetNumExternalSelectors` sums counts across sources.
- Dependencies visible here: `ExternalASTSource` / `ExternalSemaSource` APIs, `LookupResult`, `Scope`, AST declaration classes, and `llvm::IntrusiveRefCntPtr`.
- Integration role: this is infrastructure glue for composing AST readers, indexes, or plugin-provided sema sources without rewriting callers to handle multiple backends.
- Risks:
  - Result order is source-order dependent; first source wins for singular queries.
  - Aggregating methods can accumulate duplicates if underlying sources overlap.
  - Broadcast methods assume side effects are safe and idempotent across sources; conflicting implementations could be hard to debug.
- Study note: most methods are intentionally thin wrappers; the interesting behavior is the chosen merge policy per API shape.
