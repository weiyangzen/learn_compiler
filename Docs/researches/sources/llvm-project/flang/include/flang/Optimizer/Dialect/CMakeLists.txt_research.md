# Research: sources/llvm-project/flang/include/flang/Optimizer/Dialect/CMakeLists.txt

## Purpose

This CMake file defines generated FIR dialect, attribute, operation, interface, canonicalization, CUF/FIRCG/MIF, and documentation targets for the Flang optimizer dialect include tree.

## Important APIs and Data Structures

It uses `add_subdirectory`, `set(LLVM_TARGET_DEFINITIONS ...)`, `mlir_tablegen`, `add_public_tablegen_target`, `add_custom_target`, `set_target_properties`, `tablegen`, and `add_custom_command`. Generated artifacts include FIR dialect/attr/op/type includes, variable and alias interfaces, safe temporary array copy interfaces, operation move interfaces, CUDA kernel interfaces, canonicalization patterns, and FIR language reference docs.

## Control Flow

CMake first descends into child dialect directories, then schedules TableGen generation for FIR core files and interfaces. It creates public targets for consumers and a `flang-doc` target that copies generated dialect documentation to the build docs directory.

## Dependencies

The file depends on TableGen input files named in this directory and child directories `CUF`, `FIRCG`, and `MIF`. It also depends on MLIR/LLVM CMake TableGen macros and `FLANG_BINARY_DIR`.

## Integration Points

Generated headers are included by C++ dialect headers such as `FIRDialect.h`, `FIRAttr.h`, `FIROps.h`, and interface headers. Documentation generation integrates with the Flang docs build.

## Risks

Generated-header ordering is critical under parallel builds. A missing public target can cause include races. Documentation generation paths must match build-tree layout. Comments note that this replicates part of MLIR's `add_mlir_dialect` because FIR is outside the MLIR directory.

## Test/Build Signals

Build signals include successful CMake configuration, TableGen output generation, public target availability, and `flang-doc` target generation. Test signals are indirect: dialect C++ compilation and canonicalization pattern availability.
