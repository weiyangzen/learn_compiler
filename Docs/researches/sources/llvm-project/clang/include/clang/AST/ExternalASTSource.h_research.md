# Research: sources/llvm-project/clang/include/clang/AST/ExternalASTSource.h

Source group: `group-004771-6fc0e21979c9`
Grouped report: `Docs/researches/groups/group-004771-6fc0e21979c9_research.md`

## `sources/llvm-project/clang/include/clang/AST/ExternalASTSource.h`
- Purpose: defines the abstract lazy-loading interface for declarations, types, statements, visible names, layouts, and metadata that come from external AST providers such as PCH/modules/debugger sources.
- Important symbols: large virtual surface for declaration/type resolution, lazy statement/base/initializer loading, visible/lexical decl completion, redecl/type completion, module lookup, and record layout override. `CurrentGeneration` tracks lazy extensions to existing entities.
- Dependencies/configuration: uses ref-counting, `DeclarationName`, `DeclContextLookupResult`, `DenseMap`, `PointerUnion`, and `SmallVector`. The generation model is exposed to `LazyGenerationalUpdatePtr`, while offset-backed deserialization is exposed via `LazyOffsetPtr`.
- Integration role: foundational extension point used across Clang to keep ASTs partially materialized. `LazyDeclPtr`, `LazyDeclStmtPtr`, `LazyCXXCtorInitializersPtr`, `LazyCXXBaseSpecifiersPtr`, and `LazyVector` are reusable storage patterns layered on top of this API.
- Risks: lazy pointer machinery uses tagged in-place storage with endianness-sensitive byte access and placement-new tricks; it is compact but fragile. Generation-based caches only update when callers consult `get()`, so stale data is possible if clients bypass that path.
- Study notes: distinguish two patterns here: offset-backed lazy materialization (`LazyOffsetPtr`) versus generational recomputation (`LazyGenerationalUpdatePtr`). `LazyVector` is also worth studying because it preserves source order across externally loaded and locally appended elements.
