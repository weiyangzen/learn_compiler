# Research: sources/llvm-project/clang/include/clang/Sema/HLSLExternalSemaSource.h

Source group: `group-004809-683868b96596`
Grouped report: `Docs/researches/groups/group-004809-683868b96596_research.md`

## `sources/llvm-project/clang/include/clang/Sema/HLSLExternalSemaSource.h`
- Purpose: HLSL-specific semantic source layered on `ExternalSemaSource` for synthesizing builtin HLSL types/namespaces.
- Important symbols: `HLSLExternalSemaSource` stores `Sema*`, a cached `HLSLNamespace`, and a `DenseMap<CXXRecordDecl*, CompletionFunction>` for deferred completion callbacks. Key hooks are `InitializeSema`, `ForgetSema`, and `CompleteType(TagDecl*)`.
- Dependencies/configuration: inherits all external-source machinery and adds `std::function`-based completion registration plus HLSL-specific private helpers (`defineTrivialHLSLTypes`, vector/matrix aliases, forward-declared types).
- Integration role: fills in HLSL builtin record/type definitions lazily when semantic analysis encounters incomplete builtin HLSL entities.
- Risks: completion is callback-driven and stateful; stale `SemaPtr` or duplicate completions would be problematic. The behavior depends on out-of-line helper implementations not shown here.
- Study notes: the design suggests some builtin HLSL types start as forward declarations and are completed on demand rather than eagerly materialized.
