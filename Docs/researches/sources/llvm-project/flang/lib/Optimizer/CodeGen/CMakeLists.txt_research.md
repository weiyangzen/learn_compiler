# Research: sources/llvm-project/flang/lib/Optimizer/CodeGen/CMakeLists.txt

## Purpose

This `CMakeLists.txt` defines the `FIRCodeGen` library target for Flang optimizer code generation. It lists codegen source files, generated dependencies, Flang libraries, LLVM components, and MLIR libraries required to lower FIR toward LLVM-compatible IR.

## Important APIs and Data Structures

- The central build API is `add_flang_library(FIRCodeGen ...)`.
- Source files include `BoxedProcedure.cpp`, `CodeGen.cpp`, `CodeGenOpenMP.cpp`, `FIROpPatterns.cpp`, `LLVMInsertChainFolder.cpp`, `LowerRepackArrays.cpp`, `PreCGRewrite.cpp`, `RematerializeFIRBoxOps.cpp`, `TBAABuilder.cpp`, `Target.cpp`, `TargetRewrite.cpp`, and `TypeConverter.cpp`.
- Generated/build dependencies include `CUFAttrs`, `FIRDialect`, `FIROptCodeGenPassIncGen`, and `CGOpsIncGen`.
- Link groups are separated into Flang `LINK_LIBS`, LLVM `LINK_COMPONENTS`, and `MLIR_LIBS`.

## Control Flow

During CMake configuration this file declares the library and attaches its sources and dependencies. During build generation those dependencies ensure generated dialect/pass headers are available before codegen sources compile. The resulting library links against FIR, OpenACC/OpenMP support, LLVM target parser/remarks, and MLIR lowering/conversion libraries.

## Dependencies

The target depends on FIR analysis, builder, dialect, support, codegen dialect, OpenACC/OpenMP support, CUF attributes, LLVM remarks and target parser components, and many MLIR conversion/translation libraries including complex, GPU, index, math, OpenMP/OpenACC, LLVM IR translation, UB, and vector lowering libraries.

## Integration Points

`FIRCodeGen` is included by the top-level optimizer CMake dispatcher and provides the codegen passes used by Flang tools. `BoxedProcedure.cpp` from this work item is compiled into this target and relies on the listed FIR builder, dialect, support, and runtime wrapper link dependencies.

## Risks

Missing a source file removes a pass or helper from the library. Missing generated dependencies can cause intermittent parallel-build failures. Missing MLIR or FIR link libraries may compile but fail at link time when a pass references a dialect conversion or translation symbol. Overbroad dependencies can increase build time, but underdeclared dependencies are the larger correctness risk.

## Test and Build Signals

Build signals include successful configuration, parallel compilation of all listed sources, and linking of `FIRCodeGen`. Downstream signals include Flang tools loading codegen passes, FIR-to-LLVM lowering tests passing, and no unresolved symbols from MLIR conversion libraries or FIR support libraries.
