# Research: sources/llvm-project/flang/lib/Lower/CMakeLists.txt

## Purpose

This CMake file defines the `FortranLower` library, which collects Flang lowering implementation files into one build target. The target includes the core bridge from Fortran semantics/evaluate data to FIR/HLFIR/MLIR, directive lowering, runtime call lowering, symbol mapping, expression conversion, and specialized support such as CUDA Fortran, OpenACC, OpenMP, multi-image Fortran, and vector subscripts.

The file is also the linkage contract for lower-level consumers: it declares which generated dialect targets, MLIR dialect libraries, Flang optimizer libraries, parser/evaluate/semantics libraries, and LLVM components must be available when compiling and linking the lowering library.

## Important APIs/Data Structures

- `get_property(dialect_libs GLOBAL PROPERTY MLIR_DIALECT_LIBS)` and `get_property(extension_libs GLOBAL PROPERTY MLIR_EXTENSION_LIBS)` collect globally registered MLIR dialect and extension library lists.
- `add_flang_library(FortranLower ...)` creates the library target and enumerates all source files compiled into it.
- `PRECOMPILE_HEADERS` lists frequently used lowering headers such as `ConvertExpr.h`, `SymbolMap.h`, `AbstractConverter.h`, `IterationSpace.h`, `CallInterface.h`, `BoxAnalyzer.h`, `PFTBuilder.h`, and `DirectivesCommon.h`.
- `DEPENDS` declares generated or separately built targets needed before compilation, including `CUFAttrs`, `CUFDialect`, `FIRDialect`, `FIRTransforms`, `HLFIRDialect`, and `MIFDialect`.
- `LINK_LIBS`, `LINK_COMPONENTS`, `MLIR_DEPS`, and `MLIR_LIBS` encode library-level dependencies for Flang, FIR/HLFIR/CUF/MIF dialects, MLIR conversion/dialect libraries, and LLVM `Support`.

## Control Flow

CMake first reads global MLIR dialect and extension library properties into local variables. It then invokes `add_flang_library` once to define `FortranLower`.

Inside that declaration, the build target is assembled in this order:

1. Source files are listed, including the four implementation files in this work item: `CallInterface.cpp`, `ComponentPath.cpp`, `ConvertArrayConstructor.cpp`, and `CUDA.cpp`.
2. PCH reuse is disabled and a set of precompiled headers is specified for lowering-heavy includes.
3. Generated or prerequisite dialect targets are named under `DEPENDS`.
4. Flang/FIR/HLFIR/CUF/MIF libraries are named under `LINK_LIBS`.
5. LLVM `Support` and MLIR dialect/conversion libraries are named under `LINK_COMPONENTS`, `MLIR_DEPS`, and `MLIR_LIBS`.

## Dependencies

The target depends on generated dialect/attribute targets for CUDA Fortran (`CUFAttrs`, `CUFDialect`), FIR (`FIRDialect`, `FIRTransforms`), HLFIR (`HLFIRDialect`), and multi-image Fortran (`MIFDialect`).

It links to Flang support layers (`FortranSupport`, `FortranParser`, `FortranEvaluate`, `FortranSemantics`, `FortranUtils`), optimizer/lowering libraries (`FIRBuilder`, `FIRSupport`, `FIRTransforms`, `FIRDialectSupport`, `FIROpenACCSupport`), dialect libraries (`CUFDialect`, `HLFIRDialect`, `MIFDialect`), and the MLIR libraries collected from global properties plus explicit MLIR libraries such as `MLIRFuncDialect`, `MLIRLLVMDialect`, `MLIRAffineToStandard`, and `MLIRSCFToControlFlow`.

## Integration Points

`FortranLower` is the integration target for most Flang lowering source files. Adding a new lowering implementation generally requires adding the `.cpp` file here and ensuring any generated dialects or link libraries it uses are included.

The listed source files integrate multiple subsystems:

- `Bridge.cpp`, `PFTBuilder.cpp`, and `SymbolMap.cpp` connect parser/semantics state to lowering.
- `Convert*.cpp` files implement conversion of expressions, calls, types, variables, constants, and array constructors.
- `CUDA.cpp`, `OpenACC.cpp`, `OpenMP/*`, and `MultiImageFortran.cpp` integrate language extensions and directive features.
- Runtime and optimizer-facing support is linked through FIR/HLFIR dialect and builder libraries.

## Risks

The main risk is dependency drift. If a source file starts using a new dialect, generated attribute, MLIR conversion library, or Flang support library and this file is not updated, failures may appear as missing generated headers, unresolved symbols, or link-order-sensitive errors.

Precompiled headers are explicitly configured and PCH reuse is disabled. That makes the chosen header list part of build performance and correctness behavior; adding heavyweight or unstable headers can affect incremental build cost.

The use of global MLIR dialect and extension properties means the target inherits broader MLIR registration state. Changes in upstream MLIR CMake property names or contents can affect this target even if this file is unchanged.

## Test/Build Signals

Relevant build signals are successful configuration and compilation of the `FortranLower` target, successful generation of the dependent dialect/attribute targets, and successful final linkage without missing FIR/HLFIR/CUF/MIF/MLIR symbols.

The file has no direct runtime tests. Behavioral coverage is indirect through Flang lowering tests that compile Fortran inputs through FIR/HLFIR generation paths using sources from this target.
