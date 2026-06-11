# Research: sources/llvm-project/clang/lib/Sema/HeuristicResolver.cpp

Source group: `group-004961-08c333253c4a`
Grouped report: `Docs/researches/groups/group-004961-08c333253c4a_research.md`

## `sources/llvm-project/clang/lib/Sema/HeuristicResolver.cpp`
- Purpose: heuristic name/type resolver for dependent C++ constructs, intended to recover useful declarations/types from unresolved AST nodes without full template instantiation.
- Important symbols: `HeuristicResolverImpl` is per-query state with recursion protection; public entry points resolve dependent member expressions, dependent decl refs, calls, unresolved using declarations, dependent name types, template specialization types, nested-name-specifiers, and function prototype locs; core helpers are `resolveDependentMember`, `lookupDependentName`, `resolveTypeToTagDecl`, `simplifyType`, `getPointeeType`, and `resolveExprToType`.
- Dependencies/configuration: uses `ASTContext`, `DeclTemplate`, `CXXInheritance`, dependent AST node classes, and template/base lookup APIs. Filters (`NoFilter`, `NonStaticFilter`, `StaticFilter`, `ValueFilter`, `TypeFilter`, `TemplateFilter`) shape lookup results.
- Integration role: provides “best effort” semantic recovery for tooling or sema features operating on dependent code. It intentionally falls back to primary templates, default template args, smart-pointer heuristics, explicit object parameter heuristics, and base-class lookup.
- Risks/study notes: by design this can be wrong for specializations, overload sets with differing return types, unusual smart-pointer designs, or complex dependent qualifiers; several routines bail on ambiguity rather than speculate. Start with `simplifyType` and `resolveDependentMember`, then trace callers.
