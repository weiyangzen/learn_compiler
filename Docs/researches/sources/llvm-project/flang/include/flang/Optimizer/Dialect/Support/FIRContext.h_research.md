# Research: sources/llvm-project/flang/include/flang/Optimizer/Dialect/Support/FIRContext.h

## Purpose
This C++ header declares module-level context setters and getters for FIR/Flang code generation. The context records target and invocation information on an MLIR `ModuleOp` so later lowering and codegen stages can make consistent target-specific decisions.

## Important APIs/Data Structures
- Target identity APIs: `setTargetTriple`, `getTargetTriple`, `determineTargetTriple`, `setTargetCPU`, `getTargetCPU`, `setTuneCPU`, `getTuneCPU`, `setTargetFeatures`, and `getTargetFeatures`.
- Kind mapping APIs: `setKindMapping`, `getKindMapping(mlir::ModuleOp)`, and `getKindMapping(mlir::Operation *)` provide FIR kind-to-target-type mapping, with defaults when unset or when no module is reachable.
- Atomic lowering options: setters/getters for ignoring denormal mode, fine-grained memory, and remote memory in floating-point atomic lowering.
- Toolchain/invocation metadata: `setIdent`, `getIdent`, `setCommandline`, and `getCommandline`.
- Relocation/PIE APIs: `setRelocationModel`, `getRelocationModel`, `setIsPIE`, and `getIsPIE`.

## Control Flow
The header only declares APIs. The documented behavior is getter/setter based: values are associated with a module, getters return defaults when absent, and operation-based kind mapping walks to the containing module when possible. `determineTargetTriple` interprets empty, `default`, and `native` target strings.

## Dependencies
It includes MLIR LLVM target feature attributes, LLVM `StringRef`, LLVM codegen relocation model, and LLVM target triple support. It forward-declares `mlir::ModuleOp`, `mlir::Operation`, `fir::KindMapping`, and `fir::NameUniquer`.

## Integration Points
Flang frontend tools and lowering pipelines set these properties on the module. FIR type/layout helpers, runtime lowering, atomic lowering, LLVM conversion, and code emission query them to choose target triple, CPU, features, kind mapping, relocation model, PIE mode, and command-line metadata.

## Risks
Several setters document that referenced strings or `KindMapping` objects must not be deallocated while the module is live, so lifetime management is a correctness requirement. Defaults can hide missing context in tests or tools, producing valid but unintended target assumptions. Target feature and relocation metadata must stay synchronized with downstream LLVM conversion expectations.

## Test/Build Signals
Build signals are straightforward C++ compilation. Behavioral tests should set and retrieve each module context attribute, verify default behavior when unset, verify operation-to-module lookup for kind mapping, and cover target triple selection for empty/default/native target strings. Codegen tests should confirm target CPU/features, relocation model, PIE mode, and atomic lowering options affect generated LLVM IR as expected.
