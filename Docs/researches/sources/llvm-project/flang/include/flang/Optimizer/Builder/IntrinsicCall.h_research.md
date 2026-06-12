# Research: sources/llvm-project/flang/include/flang/Optimizer/Builder/IntrinsicCall.h

## Purpose
`IntrinsicCall.h` declares the main lowering interface for Fortran intrinsic functions and subroutines. It maps generic intrinsic names, result types, and lowered `ExtendedValue` arguments to FIR/MLIR operations, runtime calls, wrappers, or specialized lowering routines.

## Important APIs/Data Structures
Top-level `genIntrinsicCall` overloads accept an intrinsic name or an `IntrinsicHandlerEntry`. `LowerIntrinsicArgAs`, `ArgLoweringRule`, `IntrinsicDummyArgument`, and `IntrinsicArgumentLoweringRules` describe how each intrinsic argument is lowered as value, address, box, or inquiry operand. `IntrinsicLibrary` owns the builder/location/converter context and declares many `gen*` methods for numeric, character, array, coarray, IEEE, C interop, command, allocation, random, reduction, and GNU intrinsics. `IntrinsicHandler`, `RuntimeFunction`, `MathOperation`, `ParamTypeId`, `ParamType`, `Ty`, `genFuncType`, and `IntrinsicHandlerEntry` model lowering tables and math/runtime signatures. Utility APIs include `lookupIntrinsicHandler`, `getIntrinsicArgumentLowering`, `getAbsentIntrinsicArgument`, `genMax`, `genMin`, `genDivC`, and `genPow`.

## Control Flow
Intrinsic lowering looks up a handler by name and result type, applies argument lowering rules, and dispatches to an elemental, extended, subroutine, dual-form, math, or runtime generator. Elemental intrinsics can be outlined in wrapper functions. Runtime fallback searches for matching signatures and may insert conversions when exact math runtime support is absent.

## Dependencies
The header depends on FIR Builder/BoxValue, runtime Character/Numeric/RTBuilder helpers, runtime entry names and iostat constants, MLIR complex/LLVM/math dialects, and an optional `Fortran::lower::AbstractConverter` for lowering options.

## Integration Points
Front-end lowering and HLFIR/FIR conversion call this API for intrinsic references. Runtime builder headers provide the concrete call-generation targets, and target-specific headers such as `PPCIntrinsicCall.h` extend the same handler model.

## Risks
The table-driven design is powerful but brittle: argument lowering rules, optional handling, result cleanup ownership, wrapper naming, and result type conversion must match Fortran semantics. ABI-sensitive areas include complex math calls, vector types, runtime descriptors, and IEEE exception support.

## Test/Build Signals
Signals include intrinsic lowering FileCheck tests across scalar, elemental array, optional, descriptor, character, IEEE, reduction, and C interop cases. Compile failures reveal handler signature drift; runtime tests catch incorrect argument boxing, missing cleanup, wrong conversions, and mismatched runtime symbol signatures.
