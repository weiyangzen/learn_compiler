# Research: sources/llvm-project/clang-tools-extra/clangd/FindTarget.cpp

## Purpose
Implements target-resolution logic from clang AST nodes to named declarations and source-aware explicit reference collection.

## Important APIs and Data Structures
`TargetFinder` stores discovered declarations with `DeclRelationSet`s, tracks insertion order, and prevents recursive revisits. It has overloaded `add()` handlers for declarations, statements, types, nested-name specifiers, constructor initializers, template arguments, and concepts. `ExplicitReferenceCollector` is a `RecursiveASTVisitor` that emits `ReferenceLoc` entries from declarations, statements, type locations, nested-name specifiers, constructor initializers, Objective-C protocol locations, concepts, and `offsetof` nodes.

## Control Flow
`allTargetDecls()` dispatches a `DynTypedNode` into `TargetFinder` and returns all discovered targets with relation flags. `targetDecl()` filters by mask. `explicitReferenceTargets()` prefers template instantiations but falls back to patterns when no instantiation was seen. `findExplicitReferences()` traverses the requested AST region and reports only references with valid source name locations.

## Dependencies
Uses extensive clang AST declaration/statement/type visitors, Objective-C AST nodes, template APIs, `HeuristicResolver` for dependent lookups, clangd AST helpers, and logging.

## Integration Points
Powers go-to-definition/declaration, hover target selection, reference-based refactorings, and indexing that needs complete relation information before later filtering.

## Risks
Alias and template relation propagation is complex and easy to regress. Heuristic dependent resolution can introduce recursion, handled by the `Seen` map but still policy-sensitive. Some source references are intentionally not reported, such as destructors in selected paths or unsupported complicated cases.

## Test and Build Signals
Tests should cover typedef/using/namespace aliases, using-shadow declarations, class/function/variable template patterns and instantiations, template aliases without specialized decls, dependent member/name resolution, Objective-C category/implementation mappings, explicit reference locations, and stream formatting of relation sets.
