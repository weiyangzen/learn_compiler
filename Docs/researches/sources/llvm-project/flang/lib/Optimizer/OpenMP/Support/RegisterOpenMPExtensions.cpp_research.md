# Research: sources/llvm-project/flang/lib/Optimizer/OpenMP/Support/RegisterOpenMPExtensions.cpp

## Purpose

`RegisterOpenMPExtensions.cpp` provides the single public registration function for FIR-specific OpenMP extensions. It centralizes attribute and operation interface extension registration.

## Important APIs and Data Structures

- `fir::omp::registerOpenMPExtensions(mlir::DialectRegistry &)` is the only function implemented here.
- It calls `registerAttrsExtensions()` for FIR OpenMP attribute interface models.
- It calls `registerOpInterfacesExtensions()` for FIR operation movement models on OpenMP ops.

## Control Flow

Clients pass a dialect registry to `registerOpenMPExtensions()`. The function appends the attribute and operation interface registration callbacks to that registry. The callbacks themselves are defined in the sibling support files and execute when the relevant dialects are loaded.

## Dependencies

The file depends on `flang/Optimizer/OpenMP/Support/RegisterOpenMPExtensions.h`, which declares the registration hooks and provides MLIR registry types.

## Integration Points

This is the entry point consumed by FIR/OpenMP initialization code and by the `FIROpenMPSupport` library. It ties together `FIROpenMPAttributes.cpp` and `FIROpenMPOpsInterfaces.cpp` without exposing their implementation classes.

## Risks

The file is small but central: omitting either registration call would silently remove a class of extension behavior. Because registration is callback-based, failures may only appear later when an interface query or attribute method is needed.

## Test and Build Signals

Build signals include successful linkage of `FIROpenMPSupport`. Runtime signals include a context whose dialect registry has been passed through `registerOpenMPExtensions()` successfully recognizing FIR OpenMP attribute models and OpenMP operation movement interface models.
