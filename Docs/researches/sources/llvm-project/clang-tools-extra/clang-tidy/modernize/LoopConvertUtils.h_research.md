# Research: sources/llvm-project/clang-tools-extra/clang-tidy/modernize/LoopConvertUtils.h

## Purpose
Declares the support model for loop conversion: loop kinds, parent maps, usage records, confidence tracking, AST visitors, translation-unit tracking, and variable naming.

## Important APIs/data structures
Defines `LoopFixerKind`, `StmtParentMap`, `DeclParentMap`, `ReplacedVarsMap`, `StmtGeneratedVarNameMap`, `ComponentVector`, `Usage`, `Confidence`, `UsageResult`, `TUTrackingInfo`, and `VariableNamer`. Visitor classes expose methods for ancestor gathering, component discovery, dependency checks, declaration-name conflict checks, and index-use verification.

## Control flow
`LoopConvertCheck` creates these objects while analyzing each matched loop. `ForLoopIndexUseVisitor::findAndVerifyUsages` is the main usage gate; `TUTrackingInfo` persists generated names and replaced variables across transformations in a translation unit.

## Dependencies
Depends on clang AST context, recursive visitor, AST matchers, source locations, and LLVM dense/small containers.

## Integration points
This header is shared only within the modernize loop-convert implementation. Public free functions provide expression identity and declaration identity helpers.

## Risks
The header exposes implementation-sensitive details; changing `UsageKind`, confidence levels, or tracking maps requires coordinated updates in both `.cpp` files and tests.

## Test/build signals
Build validates declarations against implementation. Tests should compile all loop-convert paths because many helpers are template/visitor callbacks invoked indirectly.
