# Research: sources/llvm-project/flang/lib/Optimizer/Builder/CMakeLists.txt

## Purpose

This CMake file defines the `FIRBuilder` Flang library. It collects builder utilities for FIR/HLFIR generation, intrinsic calls, CUDA Fortran support, runtime-call construction, and temporary storage helpers.

## Important APIs/Data Structures

- `get_property(dialect_libs GLOBAL PROPERTY MLIR_DIALECT_LIBS)` and `get_property(extension_libs GLOBAL PROPERTY MLIR_EXTENSION_LIBS)` collect configured MLIR libraries.
- `add_flang_library(FIRBuilder ...)` declares the target.
- Source lists include core builder files, platform intrinsic builders, CUDA/Coarray helpers, and many `Runtime/*` builder files.
- `DEPENDS`, `LINK_LIBS`, `MLIR_DEPS`, and `MLIR_LIBS` wire generated dialects and MLIR libraries.

## Control Flow

CMake reads global MLIR dialect and extension library sets, declares `FIRBuilder`, adds all builder and runtime helper sources, then attaches generated dialect dependencies and link libraries. The global MLIR lists are used both as build dependencies and link libraries.

## Dependencies

The library depends on CUF attributes/dialect, FIR dialect, HLFIR dialect, MIF dialect, and MLIR dialect/extension targets. It links `FIRAnalysis`, FIR dialect support, FIR support, Fortran evaluate/support libraries, and the dialect libraries needed by builder-generated operations.

## Integration Points

`FIRBuilder` is a central dependency for lowering and optimizer code that constructs FIR, HLFIR, runtime calls, CUDA intrinsic calls, and target-specific intrinsics. The presence of `FIRAnalysis` in `LINK_LIBS` allows builder utilities to use analysis definitions where needed.

## Risks

Because this target has broad source coverage, dependency omissions can cause link failures far from the edited file. Adding a new builder source requires updating this list. Adding a new dialect operation to builder code may require adding or relying on the correct dialect in the global MLIR lists or explicit dependencies.

## Test/Build Signals

The primary signal is building `FIRBuilder` and downstream Flang lowering binaries. Runtime builder changes should be validated by lowering tests that check generated calls. CUDA intrinsic changes need CUDA Fortran lowering tests and MLIR dialect availability for NVVM, GPU, and related operations.
