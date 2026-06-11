# Research: sources/llvm-project/clang/lib/Index/IndexingContext.cpp

Source group: `group-004944-d5deee9bf92f`
Grouped report: `Docs/researches/groups/group-004944-d5deee9bf92f_research.md`

## `sources/llvm-project/clang/lib/Index/IndexingContext.cpp`
- Purpose: implements the core indexing policy engine: filtering declarations/macros, canonicalizing occurrences, attaching roles/relations, and forwarding events to `IndexDataConsumer`.
- Important symbols/configuration: `setASTContext` initializes `HeuristicResolver`; `handleDecl`, `handleReference`, `importedModule`, `handleDeclOccurrence`, and macro handlers are the main event paths. Key policies include skipping generated declarations, system-symbol filtering, template implicit-instantiation collapsing, parent adjustment for anonymous/linkage/block contexts, nameless-decl suppression, and canonical relation merging.
- Dependencies: `ASTContext`, `SourceManager`, numerous AST decl classes, `IndexDataConsumer`, `HeuristicResolver`, and `IndexSymbol` helpers like `isFunctionLocalSymbol`.
- Integration role: every AST/type traversal path funnels into this class before anything reaches consumers, so it is the semantic normalization layer for Clang indexing.
- Risks/study notes: behavior is sensitive to source-location classification (`SrcMgr::C_User` vs system), so remapped/generated files can materially change output. Template-instantiation adjustment is complex and partly name-lookup based for fields/enums/typedefs, which is correct enough for indexing but fragile if AST ownership or lookup behavior changes.
