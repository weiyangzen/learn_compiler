# Research: sources/llvm-project/flang/lib/Optimizer/Support/CMakeLists.txt

## Purpose

This CMake file defines the `FIRSupport` library, which packages shared optimizer support utilities such as data-layout handling, FIR initialization, internal name mangling helpers, and general conversion utilities.

## Important APIs and Data Structures

- The library target is `FIRSupport`.
- Sources are `DataLayout.cpp`, `InitFIR.cpp`, `InternalNames.cpp`, and `Utils.cpp`.
- Generated dependencies include `FIROpsIncGen`, `HLFIROpsIncGen`, and `MIFOpsIncGen`.
- Link libraries include `FIRDialect` and `MIFDialect`.
- MLIR libraries include LLVM IR translation/import/export, OpenACC/OpenMP translation, builtin translation, register-all dialect/extension helpers, and target LLVM IR support.
- LLVM component dependency includes `TargetParser`.

## Control Flow

The build creates a support library from the listed implementation files and links in dialect and translation infrastructure. The resulting library is available to optimizer, codegen, and tooling components that need FIR support routines.

## Dependencies

The target depends on FIR/MIF dialects, generated op declarations, MLIR dialect/extension globals, LLVM IR translation components, and LLVM target parser support.

## Integration Points

`FIRSupport` backs code that sets MLIR data layouts, registers LLVM translations, uniquifies/deconstructs names, looks up type metadata, computes allocation sizes, and formats user-facing function names. These services are used by passes and codegen across the optimizer.

## Risks

Because this support library sits below many transforms, dependency omissions can break broad parts of the build. Translation registration dependencies must match the dialects registered in `InitFIR.cpp`. Adding support utilities that use new dialects or generated ops requires updating this CMake file.

## Test and Build Signals

Build signals include successful generation and linkage of `FIRSupport`. Functional signals include FIR support utilities being available in optimizer passes, LLVM translation registration succeeding for builtin/LLVM/OpenACC/OpenMP dialects, and downstream tools linking without unresolved support symbols.
