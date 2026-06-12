# Research: sources/llvm-project/flang/lib/Optimizer/Passes/CMakeLists.txt

## Purpose

This CMake file defines the `flangPasses` library, which packages shared FIR pass pipeline construction and command-line option definitions for Flang and related test tools.

## Important APIs and Data Structures

- The library target is `flangPasses`.
- Sources are `CommandLineOpts.cpp` and `Pipelines.cpp`.
- It reads global `MLIR_DIALECT_LIBS` and `MLIR_EXTENSION_LIBS`.
- Link libraries include FIR codegen, FIR transforms, OpenMP/OpenACC transforms, HLFIR transforms, and Fortran support.
- MLIR libraries include core pass support, transforms, reconcile casts, SCF-to-CF, math/complex conversions, LLVM IR transforms, and global dialect/extension libraries.

## Control Flow

`add_flang_library()` creates the pass helper library and wires all required pass and dialect dependencies. The library is then available to tools or drivers that need to construct the standard Flang MLIR pipelines.

## Dependencies

The target depends on Flang optimizer sublibraries and MLIR pass/conversion libraries. It links LLVM `Passes` as a component.

## Integration Points

The library exports the implementation of command-line options and pipeline builders declared in Flang optimizer pass headers. It is used wherever the compiler driver or tools need `createMLIRToLLVMPassPipeline()`, `createDefaultFIROptimizerPassPipeline()`, OpenMP FIR pipeline construction, or pass registration helpers.

## Risks

Pipeline code pulls in many passes across FIR, HLFIR, OpenMP, OpenACC, and MLIR. Missing link entries can surface as unresolved symbols only in tools that use a particular pipeline path. Over-linking is less dangerous but can hide dependency ownership boundaries.

## Test and Build Signals

Build signals include successful creation of `flangPasses` and linkage of Flang tools that construct optimizer pipelines. Functional signals include pipeline registration, command-line option availability, and successful execution of FIR, HLFIR, OpenMP, OpenACC, and codegen pass sequences in test tools.
