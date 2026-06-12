# Research: sources/llvm-project/flang/include/flang/Optimizer/HLFIR/HLFIROps.h

## Purpose
`HLFIROps.h` is the public C++ include for HLFIR operation classes and operation interfaces generated from TableGen. It ties together FIR/HLFIR type support, MLIR interfaces, and generated operation declarations.

## Important APIs/data structures
The header exposes generated HLFIR op classes through `HLFIROps.h.inc` and generated interfaces through `HLFIROpInterfaces.h.inc`. It imports FIR attributes, FIR dialect/ops/types, Fortran variable interfaces, HLFIR dialect helpers, MLIR arithmetic ops, pattern matching, type inference interfaces, side-effect interfaces, and `<variant>`.

## Control flow
There is no runtime control flow in this header. The key compile-time flow is `#include` ordering: dependencies are included first, then operation interfaces, then `GET_OP_CLASSES` enables generation of op class declarations.

## Dependencies
It depends on generated artifacts from `HLFIROps.td`, FIR dialect headers, HLFIR dialect declarations, and MLIR operation interfaces.

## Integration points
Passes and builders that construct or rewrite HLFIR operations include this header. The generated op classes expose verifiers, builders, parse/print hooks, traits, and interface methods specified in `HLFIROps.td`.

## Risks
Generated include ordering is fragile: op classes may require dialect types and interfaces to be visible first. Adding new TableGen interfaces or traits may require adding new C++ includes here.

## Test/build signals
The main build signal is successful compilation of any source using HLFIR ops. Operation parser/printer, verifier, and rewrite tests provide behavioral coverage for the generated declarations exposed here.
