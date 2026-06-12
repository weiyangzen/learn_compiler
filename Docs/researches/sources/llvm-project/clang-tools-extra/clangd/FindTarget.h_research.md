# Research: sources/llvm-project/clang-tools-extra/clangd/FindTarget.h

## Purpose
Declares APIs for determining which named declarations an AST node or explicit source reference targets.

## Important APIs and Data Structures
`DeclRelation` labels target paths as `TemplateInstantiation`, `TemplatePattern`, `Alias`, or `Underlying`. `DeclRelationSet` is a bitset wrapper with mask operations. `ReferenceLoc` stores qualifier, name location, declaration/reference flag, and target declarations. Main APIs are `targetDecl()`, `allTargetDecls()`, `findExplicitReferences()`, and `explicitReferenceTargets()`.

## Control Flow
Callers pass a `DynTypedNode` and relation mask to collect target declarations, or traverse statements/declarations/AST contexts to emit explicitly written source references.

## Dependencies
Uses clang AST context, type traits, nested-name specifiers, statements, source locations, `HeuristicResolver`, LLVM vectors, and raw streams.

## Integration Points
Used by xrefs, hover, code actions, refactorings, and indexing paths that need target declarations independent of libIndex source callbacks.

## Risks
Mask semantics are subtle: callers must decide whether aliases, underlying declarations, template patterns, and template instantiations are wanted. Dependent code may require `HeuristicResolver` and still produce empty targets.

## Test and Build Signals
Tests should cover aliases, typedefs, using declarations, namespace aliases, templates, dependent references, Objective-C references, labels, macros through traversal callers, and relation-set filtering.
