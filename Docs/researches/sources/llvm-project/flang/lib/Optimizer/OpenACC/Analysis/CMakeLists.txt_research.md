# Research: sources/llvm-project/flang/lib/Optimizer/OpenACC/Analysis/CMakeLists.txt

## Purpose

This CMake file defines the `FIROpenACCAnalysis` Flang library. The library currently consists of `FIROpenACCSupportAnalysis.cpp`, which provides FIR-specific policy hooks for OpenACC support analysis.

## Important APIs/Data Structures

The important build API is `add_flang_library(FIROpenACCAnalysis ...)`. It declares one source file, direct Flang dependencies, link libraries, and MLIR dependencies/libraries.

The declared source is:

- `FIROpenACCSupportAnalysis.cpp`

The declared Flang dependencies and link libraries include CUF attributes/dialect support, FIR analysis and dialect support, FIR OpenACC support, and HLFIR dialect support.

## Control Flow

CMake processes this file when the parent OpenACC optimizer directory calls `add_subdirectory(Analysis)`. The `add_flang_library` call registers compilation of the analysis source and wires it against the support libraries it uses.

There is no runtime control flow in this file; its behavior is build graph construction.

## Dependencies

The `DEPENDS` and `LINK_LIBS` sections name `CUFAttrs`, `CUFDialect`, `FIRAnalysis`, `FIRDialect`, `FIROpenACCSupport`, and `HLFIRDialect`. The `MLIR_DEPS` and `MLIR_LIBS` sections name `MLIROpenACCDialect` and `MLIROpenACCUtils`.

These dependencies match the analysis implementation's use of CUF procedure attributes, FIR types, FIR OpenACC utility helpers, and default MLIR OpenACC support utilities.

## Integration Points

`FIROpenACCAnalysis` integrates the analysis implementation into the Flang optimizer build. The library can be linked by OpenACC transforms or validation code that need FIR-aware answers about symbol validity, value capture legality, recipe names, and variable names.

Its dependency on `FIROpenACCSupport` creates a layering relationship: analysis uses reusable FIR/OpenACC support helpers rather than duplicating utility logic.

## Risks

Because this file controls link visibility, missing dependencies will show up as compile or link failures rather than source-level diagnostics. Over-linking can hide layering issues, while under-linking can break incremental builds when implementation details change.

The analysis library depends on both FIR and HLFIR dialect pieces. If the implementation stops using a dependency, this file may retain stale build edges unless it is kept synchronized.

## Test/Build Signals

The primary signal is a successful CMake configure and build of the `FIROpenACCAnalysis` target. Link failures involving OpenACC utilities, CUF attributes, or FIR dialect symbols would point back to this file's dependency lists. Functional signals come from OpenACC analysis or transform tests that load this library and exercise FIR-specific support decisions.
