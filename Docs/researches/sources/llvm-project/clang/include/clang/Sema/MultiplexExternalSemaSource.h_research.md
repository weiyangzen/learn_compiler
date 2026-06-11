# Research: sources/llvm-project/clang/include/clang/Sema/MultiplexExternalSemaSource.h

Source group: `group-004809-683868b96596`
Grouped report: `Docs/researches/groups/group-004809-683868b96596_research.md`

## `sources/llvm-project/clang/include/clang/Sema/MultiplexExternalSemaSource.h`
- Purpose: fan-out adapter that combines multiple `ExternalSemaSource` / `ExternalASTSource` providers behind one interface.
- Important symbols: `MultiplexExternalSemaSource` holds a `SmallVector<IntrusiveRefCntPtr<ExternalSemaSource>, 2>` and overrides nearly the entire `ExternalASTSource` and `ExternalSemaSource` surface to dispatch queries to all attached sources.
- Dependencies/configuration: inherits both AST and Sema extension contracts, so it touches declarations, selectors, lexical/visible lookup, layout, comments, late templates, typo correction, deferred diagnostics, and more.
- Integration role: allows Clang to stack multiple external providers, such as serialized AST plus custom semantic source, without changing downstream consumers.
- Risks: combining sources can duplicate appended results unless implementations or the multiplexer deduplicate carefully. Order matters for APIs like `CorrectTypo` and `MaybeDiagnoseMissingCompleteType` that short-circuit on first useful answer. Any source with side effects must tolerate repeated multiplexed calls.
- Study notes: this header is about composition policy. For append-style APIs it aggregates; for query-style APIs it likely probes in order until success.
