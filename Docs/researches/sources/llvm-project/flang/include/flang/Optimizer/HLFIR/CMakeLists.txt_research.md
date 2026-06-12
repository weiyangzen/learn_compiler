# Research: sources/llvm-project/flang/include/flang/Optimizer/HLFIR/CMakeLists.txt

## Purpose
This CMake file defines the TableGen generation rules for the HLFIR dialect, HLFIR types and attributes, HLFIR operations, operation interfaces, and HLFIR pass declarations.

## Important APIs/data structures
The file does not declare C++ APIs directly. Its important build artifacts are generated `.inc` files: `HLFIRTypes.h.inc`, `HLFIRTypes.cpp.inc`, `HLFIRDialect.h.inc`, `HLFIRDialect.cpp.inc`, `HLFIRAttributes.h.inc`, `HLFIRAttributes.cpp.inc`, `HLFIREnums.h.inc`, `HLFIREnums.cpp.inc`, `HLFIROpInterfaces.h.inc`, `HLFIROpInterfaces.cpp.inc`, `HLFIROps.h.inc`, `HLFIROps.cpp.inc`, and `Passes.h.inc`.

## Control flow
The build first sets `LLVM_TARGET_DEFINITIONS` to `HLFIROpBase.td` and emits dialect/type/attribute/enum artifacts. It then switches the target definitions to `HLFIROps.td` for op interface and op declarations/definitions. Finally it uses `Passes.td` to generate pass declarations and registers `HLFIROpsIncGen` as a public TableGen target.

## Dependencies
It depends on MLIR TableGen macros such as `mlir_tablegen` and `add_public_tablegen_target`, plus the local HLFIR TableGen files named above.

## Integration points
The generated includes are consumed by `HLFIRDialect.h`, `HLFIROps.h`, and `Passes.h`. Downstream libraries must depend on `HLFIROpsIncGen` so generated headers exist before compilation.

## Risks
Changing a TableGen filename, dialect name, or generated include name without updating C++ includes will break incremental builds. Missing generated pass or op declarations can surface as compile failures far from this CMake file.

## Test/build signals
The primary signal is a successful build of HLFIR headers and libraries. A clean build is more informative than an incremental build because stale `.inc` files can hide ordering mistakes.
