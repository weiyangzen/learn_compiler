# Research: sources/llvm-project/flang/lib/Optimizer/OpenMP/Support/CMakeLists.txt

## Purpose

This CMake file defines the `FIROpenMPSupport` Flang library. The library packages FIR-specific OpenMP extension registration, attribute interface models, and operation interface models used by the optimizer.

## Important APIs and Data Structures

- The library target is `FIROpenMPSupport`.
- Sources are `FIROpenMPAttributes.cpp`, `FIROpenMPOpsInterfaces.cpp`, and `RegisterOpenMPExtensions.cpp`.
- Declared dependencies include `FIRBuilder` and `FIRDialect`.
- Link libraries include `FIRBuilder`, `FIRDialect`, and `MLIROpenMPDialect`.
- MLIR dependency and library sections both reference `MLIROpenMPDialect`.

## Control Flow

During the build, `add_flang_library()` creates a reusable support library from the three OpenMP support implementation files. Consumers that link this library gain the registration functions needed to attach FIR extension models to OpenMP/FIR dialect constructs.

## Dependencies

The target depends on FIR builder and dialect components and the MLIR OpenMP dialect. It also reads the global `MLIR_DIALECT_LIBS` property, although this target explicitly links only the OpenMP dialect from MLIR in the listed CMake content.

## Integration Points

This library is the build-system anchor for `fir::omp::registerOpenMPExtensions()`. It supports optimizer initialization paths that need FIR OpenMP attribute/interface behavior registered with an MLIR dialect registry.

## Risks

Missing any of the three implementation files would leave either attribute interfaces, operation interfaces, or top-level extension registration unavailable. Link dependency drift is a risk if the implementation starts using additional dialects or builder facilities without updating this target.

## Test and Build Signals

Build signals include successful construction and linkage of `FIROpenMPSupport`. Functional signals include clients being able to call OpenMP extension registration and then use FIR OpenMP attribute and operation interface models without missing-interface diagnostics.
