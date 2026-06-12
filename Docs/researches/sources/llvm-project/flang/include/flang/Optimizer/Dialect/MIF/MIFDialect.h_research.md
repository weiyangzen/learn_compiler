# Research: sources/llvm-project/flang/include/flang/Optimizer/Dialect/MIF/MIFDialect.h

## Purpose
This header exposes the generated C++ declaration for the Multi-Image Fortran dialect. It collects the MLIR dependencies needed by generated dialect and operation declarations, then includes `MIFDialect.h.inc`.

## Important APIs/Data Structures
- The generated `mif::MIFDialect` class is included from `flang/Optimizer/Dialect/MIF/MIFDialect.h.inc`.
- The header brings in MLIR dialect, operation definition/implementation, symbol table, bytecode op interface, call interfaces, infer-type interface, side-effect interfaces, and vector interfaces.

## Control Flow
There is no explicit runtime control flow. The header establishes include dependencies and relies on generated TableGen output for dialect registration, namespace, and class declarations.

## Dependencies
It depends on MLIR IR core headers and interface headers. It depends on generated output from `MIFDialect.td`, produced by the local CMake TableGen rules.

## Integration Points
`MIFOps.h` includes this header so generated MIF operation classes are associated with the dialect. Dialect registration, parser/printer support, and any code using MIF operations need this header.

## Risks
Generated include availability is required for compilation. The header currently includes broad MLIR interface dependencies, which is convenient for generated code but can increase rebuild impact. Any change to the dialect TableGen namespace or class name must remain synchronized with code that includes and registers the dialect.

## Test/Build Signals
Build validation is successful generation and compilation of `MIFDialect.h.inc` users. Runtime/test signals are dialect registration and parsing/printing MIF IR snippets using `mif` operations.
