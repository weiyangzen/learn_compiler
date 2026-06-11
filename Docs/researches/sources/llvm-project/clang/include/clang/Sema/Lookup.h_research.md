# Research: sources/llvm-project/clang/include/clang/Sema/Lookup.h

Source group: `group-004809-683868b96596`
Grouped report: `Docs/researches/groups/group-004809-683868b96596_research.md`

## `sources/llvm-project/clang/include/clang/Sema/Lookup.h`
- Purpose: semantic name-lookup result container and related consumer/result helpers for Clang Sema.
- Important symbols: `LookupResult` stores result kind (`Found`, `FoundOverloaded`, `Ambiguous`, etc.), ambiguity kind, unresolved decl set, optional base paths, naming class/base object type for access checking, lookup configuration flags, and delayed diagnostic behavior in its destructor. It also provides a mutable `Filter` API for result rewriting/removal. `VisibleDeclConsumer` is the callback interface for enumerating visible decls. `ADLResult` stores canonicalized argument-dependent lookup candidates.
- Dependencies/configuration: tied to `Sema::LookupNameKind`, redeclaration modes, access control, module visibility/reachability, class lookup/base paths, and `UnresolvedSet`.
- Integration role: this is the standard transport object passed through name lookup. It not only stores matches but also drives access/ambiguity diagnostics automatically unless suppressed. It also mediates module visibility and redeclaration lookup rules.
- Risks: destructor-triggered diagnostics mean lifetime matters; temporary results use a special constructor specifically to disable diagnostics. The object is mutable in nuanced ways (`resolveKind`, `resolveKindAfterFilter`, suppression flags), so callers must understand when it is “finalized”. Visibility vs reachability vs hidden-decl rules are subtle and module-sensitive.
- Study notes: `LookupResult` is not just a bag of decls; it encodes lookup policy, deferred diagnostics, and class-access context.
