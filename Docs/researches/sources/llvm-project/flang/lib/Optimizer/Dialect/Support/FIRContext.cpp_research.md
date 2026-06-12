# Research: sources/llvm-project/flang/lib/Optimizer/Dialect/Support/FIRContext.cpp

## Purpose
`FIRContext.cpp` stores and retrieves FIR-related module context attributes: target triple, kind mapping, CPU names, target features, atomic memory flags, identity/command-line strings, relocation model, PIE flag, and target-triple normalization.

## Important APIs and Data Structures
- Target APIs: `setTargetTriple`, `getTargetTriple`, and `determineTargetTriple`.
- Kind APIs: `setKindMapping`, `getKindMapping(mlir::ModuleOp)`, and `getKindMapping(mlir::Operation *)`.
- CPU/features APIs: `setTargetCPU`, `getTargetCPU`, `setTuneCPU`, `getTuneCPU`, `setTargetFeatures`, and `getTargetFeatures`.
- Atomic flags: `setAtomicIgnoreDenormalMode`, `getAtomicIgnoreDenormalMode`, `setAtomicFineGrainedMemory`, `getAtomicFineGrainedMemory`, `setAtomicRemoteMemory`, and `getAtomicRemoteMemory`.
- Metadata APIs: `setIdent`, `getIdent`, `setCommandline`, `getCommandline`.
- Codegen flags: `setRelocationModel`, `getRelocationModel`, `setIsPIE`, and `getIsPIE`.
- Attribute keys include `fir.kindmap`, `fir.defaultkind`, `fir.target_cpu`, `fir.tune_cpu`, atomic flag names, `fir.target_features`, `fir.relocation_model`, and `fir.is_pie`.

## Control Flow
Setters attach MLIR attributes to the module, using string, unit, integer, or LLVM target-feature attributes as appropriate. Boolean setters add a `UnitAttr` when true and remove the attribute when false. Getters read attributes and return defaults when missing: host/default target triple, empty string refs, null target feature attr, default `KindMapping`, conservative `Reloc::PIC_`, or false for unit flags. `determineTargetTriple` maps empty/default to the default target triple, `native` to the process triple, and otherwise passes the input string through.

## Dependencies
The file depends on FIR context and kind mapping headers, MLIR LLVM dialect attribute names, builtin MLIR attributes and modules, and LLVM target parser host utilities.

## Integration Points
Frontends and driver-controlled pipelines set these module attributes before optimization and lowering. Later FIR/HLFIR transformations and LLVM lowering read them to make type, ABI, codegen, and runtime decisions. `getKindMapping(Operation *)` lets any operation find the nearest parent module's mapping.

## Risks
- `getKindMapping(Operation *)` assumes a parent module exists; malformed standalone operations could lead to invalid module handling.
- Target triples are not normalized beyond special `default` and `native` handling.
- Missing or invalid relocation attributes silently fall back to PIC, which is conservative but may hide producer bugs.
- Empty string setters intentionally do nothing, so clearing an existing string attribute requires separate attribute removal.

## Test/Build Signals
Build coverage comes from `FIRDialectSupport`. Tests should set and round-trip all module attributes, verify boolean removal behavior, check default/native target triple handling, validate kind map persistence, and confirm invalid relocation values fall back to PIC.
