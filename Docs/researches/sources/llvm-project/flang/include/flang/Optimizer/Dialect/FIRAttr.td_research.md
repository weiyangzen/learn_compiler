# Research: sources/llvm-project/flang/include/flang/Optimizer/Dialect/FIRAttr.td

## Purpose

`FIRAttr.td` defines TableGen FIR attributes, enums, resources, and attribute interfaces used throughout FIR and related dialect lowering.

## Important APIs and Data Structures

The file defines variable flag bit enums, procedure flags, box field enums, reduction attributes, debugging resource, lower-bound modifier enum, location-kind attrs, pack-array heuristics, OpenACC/OpenMP safe temp array copy attrs, locality specifier attrs, inline attrs, USE rename attrs, and OpenACC Fortran variable info attrs.

## Control Flow

TableGen generates enum and attribute classes plus parsing/printing hooks according to each definition. Runtime code attaches, reads, and verifies these attributes on FIR and related operations.

## Dependencies

It includes `FIRDialect.td`, OpenACC attributes, and MLIR enum attribute support. Some attrs implement OpenACC variable info or safe temporary array copy interfaces.

## Integration Points

The generated includes are consumed by `FIRAttr.h`. FIR ops, OpenACC/OpenMP lowering, alias analysis, debug side effects, array packing, procedure lowering, and module USE handling rely on these attributes.

## Risks

Bit positions and enum values affect serialized IR and compatibility. Some flags encode Fortran semantics where absence has meaning, such as recursive and impure defaults. OpenACC/OpenMP safety attrs must align with external model implementations.

## Test/Build Signals

Build signals include successful generation of enum and attr include files. Test signals include parse/print coverage, lowering tests producing expected flags, verifier tests for operation attributes, and OpenACC/OpenMP temporary-copy safety tests.
