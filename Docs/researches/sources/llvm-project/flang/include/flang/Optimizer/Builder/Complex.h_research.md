# Research: sources/llvm-project/flang/include/flang/Optimizer/Builder/Complex.h

## Purpose
`Complex.h` declares a small FIR builder helper for creating and manipulating complex values.

## Important APIs/Data Structures
- `fir::factory::Complex` stores a `FirOpBuilder` and location.
- `Part` identifies real and imaginary fields with indices matching `fir::InsertValueOp` and `fir::ExtractValueOp`.
- `getComplexPartType`, `createComplex`, `extractComplexPart`, `extractParts`, and `insertComplexPart` are the public operations.

## Control Flow
`extractComplexPart` and `insertComplexPart` dispatch to templated `extract`/`insert` based on the requested part. The templates create FIR aggregate extract/insert operations with an index attribute for part 0 or 1. `createPartId` builds the matching index constant.

## Dependencies
The header depends on FIR builder support and FIR aggregate value operations made available through `FIRBuilder.h`.

## Integration Points
Complex expression lowering and intrinsic lowering use this helper to construct complex values and access real/imaginary parts in a uniform FIR form.

## Risks
The numeric values of `Part` are ABI-like within FIR aggregate ops; changing them would swap real and imaginary components. Type selection must match the complex element type.

## Test/Build Signals
Tests should cover complex construction from real/imag parts, extracting both parts, inserting updated parts, and use across different real kinds. Build coverage catches FIR op signature changes.
