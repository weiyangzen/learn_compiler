# Research: sources/llvm-project/flang/include/flang/Lower/Bridge.h

## Purpose
This header declares `LoweringBridge`, the main interface that converts parsed and semantically checked Fortran programs into FIR/MLIR modules.

## Important APIs/Data Structures
`LoweringBridge::create()` constructs a bridge from MLIR context, semantic context, default kinds, intrinsic table, target characteristics, cooked sources, target triple, kind map, lowering options, environment defaults, language features, target machine, target options, and codegen options. The class owns an `mlir::OwningOpRef<mlir::ModuleOp>`, function and OpenACC statement contexts, and references to shared compiler configuration.

## Control Flow
Clients create the bridge, optionally parse an MLIR input file for testing via `parseSourceFile()`, or call `lower(program, semanticsContext)` to cross from parse tree and semantic residuals to MLIR. `getModuleAndRelease()` transfers module ownership after lowering.

## Dependencies
The header depends on frontend codegen/target options, abstract converter, lowering environment/default/options/statement context, FIR builder and kind mapping, MLIR modules, LLVM target machine, and parser/semantic/evaluate forward declarations.

## Integration Points
`FrontendActions::CodeGenAction` creates and uses `LoweringBridge` during code generation. Parser actions call `parseAndLowerTree()` with a bridge. Lowering helpers interact with the concrete converter behind the bridge through `AbstractConverter`.

## Risks
The bridge stores references to many externally owned option and context objects, so lifetimes must exceed lowering. Module ownership transfer must be used exactly once. The constructor is private and copy construction is disabled, reinforcing controlled creation.

## Test/Build Signals
Lowering tests should confirm module creation, MLIR input parsing for tests, Fortran program lowering, kind mapping, target option propagation, environment defaults, and module release behavior.
