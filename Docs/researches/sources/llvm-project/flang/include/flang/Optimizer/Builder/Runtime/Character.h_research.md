# Research: sources/llvm-project/flang/include/flang/Optimizer/Builder/Runtime/Character.h

## Purpose
`Runtime/Character.h` declares runtime-call builders for character intrinsics and character comparison. It covers adjustment, comparison, C-string conversion, INDEX, REPEAT, TRIM, SCAN, VERIFY, SPLIT, and TOKENIZE forms.

## Important APIs/Data Structures
Key APIs include `genAdjustL`, `genAdjustR`, two overloads of `genCharCompare`, `genFCString`, `genIndex`, `genIndexDescriptor`, `genRepeat`, `genTrim`, `genScanDescriptor`, `genScan`, `genVerifyDescriptor`, `genVerify`, `genSplit`, `genTokenize`, and `genTokenizePositions`. Arguments are MLIR values representing result boxes, string boxes, raw character buffers, lengths, logical flags, positions, kind values, and optional boxes.

## Control Flow
Lowering selects direct raw-buffer calls for simple scalar character operations and descriptor-based calls when arrays, boxed optional arguments, or result descriptors are involved. Result-producing intrinsics typically receive an unallocated allocatable result box that the runtime allocates. Comparison returns a scalar MLIR value.

## Dependencies
The header includes MLIR arith and func ops and forward declares `fir::ExtendedValue` and `fir::FirOpBuilder`. It relies on FIR character/box conventions and runtime character entry points.

## Integration Points
This API is used by generic intrinsic lowering in `IntrinsicCall.h` and by any lowering path needing character comparisons or character intrinsic results. It bridges `ExtendedValue` character representations to runtime calls.

## Risks
Character KIND, LEN, optional flags, descriptor-vs-raw calling convention, and result allocation ownership must be correct. Intrinsics like TOKENIZE and F_C_STRING have multiple forms and optional behavior, which increases mismatch risk.

## Test/Build Signals
Tests should cover scalar and array character intrinsics, different character kinds, optional `BACK` and `ASIS` arguments, descriptor-based INDEX/SCAN/VERIFY, TOKENIZE forms, and result cleanup. FileCheck should verify raw vs descriptor runtime call selection.
