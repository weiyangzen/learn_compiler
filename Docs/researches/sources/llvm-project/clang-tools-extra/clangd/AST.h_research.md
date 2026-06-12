# Research: sources/llvm-project/clang-tools-extra/clangd/AST.h

## Purpose
`AST.h` declares clangd's shared AST utility surface for names, symbols, types, qualification, template instantiations, Objective-C declarations, and forwarding-function heuristics.

## Important APIs/data structures
- Declaration/name APIs include `isImplementationDetail()`, `nameLocation()`, `printQualifiedName()`, `printNamespaceScope()`, `printUsingNamespaceName()`, `printName()`, and Objective-C printers.
- Symbol APIs include `getSymbolID()` overloads and `preferredIncludeDirective()`.
- Type/template APIs include `printType()`, specialization predicates, `getQualifierLoc()`, `declaredType()`, `getDeducedType()`, `getContainedAutoParamType()`, and `getOnlyInstantiation()`.
- Attribute and qualification APIs include `getAttributes()` and two `getQualification()` overloads.
- Safety and forwarding APIs include `hasUnstableLinkage()`, `isDeeplyNested()`, `resolveForwardingParameters()`, `isExpandedFromParameterPack()`, `isLikelyForwardingFunction()`, and `searchConstructorsInForwardingFunction()`.

## Control flow
The header groups pure helper declarations. Callers pass AST context, declaration context, source location, resolver, and visible namespace information as needed; implementation in `AST.cpp` performs traversal and formatting.

## Dependencies
It depends on clangd `Headers`, index `Symbol` and `SymbolID`, Clang AST declarations/type locations/source locations/macro info, LLVM strings, and standard containers.

## Integration points
This is a central include for clangd features that need AST-derived information without owning AST traversal logic.

## Risks
Many declarations expose heuristic behavior documented in comments, especially macro IDs, include directive preference, textual qualification, unstable linkage, and forwarding-function resolution. Callers should treat results as best-effort where documented.

## Test/build signals
Compilation validates broad clangd API compatibility. Tests should target consumers in hover, completion, include insertion, indexing, and forwarding-parameter support.
