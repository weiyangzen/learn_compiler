# Research: sources/llvm-project/flang/lib/Optimizer/Builder/Runtime/Character.cpp

## Purpose

This file emits runtime calls for Fortran `CHARACTER` operations and intrinsics. It handles adjustment, comparison, C-string conversion, `INDEX`, `REPEAT`, `TRIM`, `SCAN`, `VERIFY`, `TOKENIZE`, and `SPLIT`, with both scalar-buffer and descriptor-based variants where needed.

## Important APIs/data structures

Public helpers include `genAdjustL`, `genAdjustR`, two overloads of `genCharCompare`, `genFCString`, two overloads of `genIndex`, `genIndexDescriptor`, `genRepeat`, `genTrim`, `genScanDescriptor`, `genScan`, `genVerifyDescriptor`, `genTokenize`, `genTokenizePositions`, `genVerify`, and `genSplit`.

Internal helpers include `genCharacterSearch`, which builds descriptor-based search calls with result, strings, `BACK`, kind, and source location operands; `discoverKind`, which recovers character kind from nested FIR types; `genAdjust`; and `allocateIfNotInMemory`, which materializes scalar values into temporary memory when runtime APIs require addresses.

## Control flow

Character kind drives runtime selection for scalar comparisons/searches: kind 1, 2, or 4 maps to distinct runtime symbols, while unsupported kinds produce fatal errors. Descriptor forms use generic runtime routines and pass explicit kind values. Comparison returns a runtime tri-state integer, compares it to zero with the requested MLIR integer predicate, and returns an `i1`.

Most result-producing transformational intrinsics take a preallocated result descriptor box and emit a no-result runtime call that fills it. Scalar search forms return the runtime result value directly.

## Dependencies

The file depends on character and box builder utilities, `RTBuilder`, `Todo`, `flang/Runtime/character.h`, and MLIR func ops. It uses FIR type inspection for character, sequence, box-char, and box types.

## Integration points

Intrinsic lowering uses these helpers whenever character operations require runtime support. The file bridges FIR extended values and runtime descriptors, especially for optional `BACK`, result boxes, kind-specific scalar entry points, and source diagnostics.

## Risks

Unsupported character kinds are hard fatal errors. `discoverKind` assumes the incoming type tree ultimately contains a FIR character type. Scalar helpers assert that boxed character values use descriptor variants instead. Source location indices must match runtime signatures. Temporary allocation in `allocateIfNotInMemory` is necessary for scalar-by-value cases and would be risky if omitted.

## Test/build signals

Tests should cover kinds 1, 2, and 4 for comparison/search, descriptor and scalar `INDEX`/`SCAN`/`VERIFY`, optional `BACK`, `TRIM`, `REPEAT`, tokenization, split, and C-string conversion. Negative or unsupported kind paths should be covered by diagnostic tests where practical. MLIR verification should catch invalid result box and call signatures.
