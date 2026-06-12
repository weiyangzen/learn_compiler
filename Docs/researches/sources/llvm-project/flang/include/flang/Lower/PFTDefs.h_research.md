# Research: sources/llvm-project/flang/include/flang/Lower/PFTDefs.h

## Purpose
`PFTDefs.h` provides small shared declarations and aliases used by PFT construction and lowering without pulling in the full PFT builder header.

## Important APIs/Data Structures
- `definedInCommonBlock`, `symbolIsGlobal`, and `defaultRecursiveFunctionSetting` are shared lowering predicates/settings.
- `pft::SomeExpr`, `SymbolRef`, and `Label` define common PFT vocabulary.
- `LabelSet`, `SymbolLabelMap`, and `LabelEvalMap` support assigned-goto and label-to-evaluation mapping.

## Control Flow
The header only declares functions and aliases; control flow lives in implementations and PFT users.

## Dependencies
It depends on LLVM dense maps, small sets, string refs, and forward declarations for MLIR blocks, semantic symbols/scopes/context, evaluate expressions, and common references.

## Integration Points
`PFTBuilder.h` and lowering code share these aliases for labels, symbol references, and label maps. The global/common-block predicates are used when deciding storage location and linkage.

## Risks
Label type width and map key identity must remain consistent with parser label semantics and semantic symbol references. Incorrect global/common-block predicates affect variable allocation and name/linkage decisions.

## Test/Build Signals
Build coverage catches declaration drift. Behavioral tests should cover global symbol classification, common block detection, recursive default policy, and assigned-goto label maps.
