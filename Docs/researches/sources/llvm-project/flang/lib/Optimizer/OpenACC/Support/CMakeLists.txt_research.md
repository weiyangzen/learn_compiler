# Research: sources/llvm-project/flang/lib/Optimizer/OpenACC/Support/CMakeLists.txt

## Purpose

This CMake file defines the `FIROpenACCSupport` Flang library. The library groups FIR-specific OpenACC support code for attributes, operation interfaces, type interfaces, utility helpers, and registration of OpenACC extensions.

## Important APIs/Data Structures

The build target is declared with `add_flang_library(FIROpenACCSupport ...)`. Its source list is:

- `FIROpenACCAttributes.cpp`
- `FIROpenACCOpsInterfaces.cpp`
- `FIROpenACCTypeInterfaces.cpp`
- `FIROpenACCUtils.cpp`
- `RegisterOpenACCExtensions.cpp`

The file also reads the global `MLIR_DIALECT_LIBS` property into `dialect_libs`, though the local target declaration explicitly names the MLIR OpenACC dependencies and libraries it needs.

## Control Flow

CMake processes this file when the OpenACC parent directory adds the `Support` subdirectory. The `add_flang_library` call creates a library target and records compile-time dependencies, link libraries, MLIR tablegen/dialect dependencies, and MLIR link libraries.

There is no runtime control flow in this file.

## Dependencies

The target depends on CUF attributes/dialect support, FIR builder/dialect/support libraries, FIR codegen dialect, HLFIR dialect, and MLIR OpenACC dialect/utilities. These match the support implementation files, which attach external interfaces to FIR types and operations and generate FIR/HLFIR code for OpenACC recipes.

## Integration Points

`FIROpenACCSupport` is a shared support layer for OpenACC analysis and transforms. Analysis links against it for naming and support utilities, while transforms can rely on the registered external models for mappability, pointer-like behavior, reductions, global symbol handling, and operation movement.

## Risks

This library is a dependency hub. Missing a source file or dependency can break registration of external models in ways that appear later as missing interface implementations. Overly broad dependencies can obscure layering mistakes, especially between FIR dialect, FIR codegen dialect, and HLFIR utilities.

## Test/Build Signals

Successful build of `FIROpenACCSupport` is the direct signal. Link failures around FIR builder, CUF attributes, MLIR OpenACC interfaces, or HLFIR helper symbols indicate this target's dependency list may be incomplete. Runtime/pass tests should also confirm that OpenACC extension registration exposes the expected FIR external interfaces.
