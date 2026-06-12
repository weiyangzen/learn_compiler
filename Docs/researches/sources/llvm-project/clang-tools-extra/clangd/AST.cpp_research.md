# Research: sources/llvm-project/clang-tools-extra/clangd/AST.cpp

## Purpose
`AST.cpp` implements clangd AST utilities for source names, symbol IDs, type printing, template specialization detection, deduced types, qualification, Objective-C naming, and forwarding-function analysis.

## Important APIs/data structures
- Name and location helpers include `isImplementationDetail()`, `nameLocation()`, `printQualifiedName()`, `printName()`, `printNamespaceScope()`, and `getQualifierLoc()`.
- Symbol helpers include declaration and macro `getSymbolID()` plus `preferredIncludeDirective()`.
- Type/template helpers include `printType()`, specialization predicates, `declaredType()`, `getDeducedType()`, `getContainedAutoParamType()`, `getOnlyInstantiation()`, and `getAttributes()`.
- Qualification helpers compute the shortest visible nested-name specifier using AST contexts or textual visible namespaces.
- Forwarding helpers include `resolveForwardingParameters()`, `isExpandedFromParameterPack()`, `isLikelyForwardingFunction()`, and `searchConstructorsInForwardingFunction()`.
- Internal visitors include `DeducedTypeVisitor`, `ForwardingCallVisitor`, and `ForwardingToConstructorVisitor`.

## Control flow
The file is organized into independent utility clusters. Printing functions configure `PrintingPolicy` to suppress unwritten scopes and produce clangd-friendly names. Deduced-type lookup traverses the AST looking for `auto`, `decltype`, and implicit template-parameter locations. Qualification walks parent contexts until a common ancestor or visible namespace is reached. Forwarding analysis identifies parameter packs, follows calls that forward them, bounds recursion, and returns resolved parameter or constructor declarations.

## Dependencies
The implementation depends on Clang AST, ObjC declarations, recursive visitors, pretty printing, source management, heuristic resolver, USR generation, clangd `SourceCode` and `Headers`, and LLVM containers/streams.

## Integration points
These utilities are used across clangd features such as indexing, hover, completion, include insertion, rename, and code actions. `ASTSignals.cpp` calls `preferredIncludeDirective()`, `getSymbolID()`, and `printNamespaceScope()`.

## Risks
Several functions are heuristic: implementation-detail detection depends on spelled source locations, macro symbol IDs use location-sensitive USRs, qualification with textual namespaces can be wrong in ambiguous namespace layouts, and forwarding analysis has recursion/depth limits. Deduced-type lookup traverses the whole AST and depends on available instantiations and heuristic resolver support.

## Test/build signals
Unit tests should cover Objective-C names, anonymous declarations, inline namespaces, macro and declaration symbol IDs, include directive preference, `auto`/`decltype` hover types, template specializations, attributes, qualification with using directives, unstable linkage during completion, and forwarding factories such as `make_unique`.
