# Research: sources/llvm-project/flang/include/flang/Optimizer/Support/Utils.h

## Purpose
`Support/Utils.h` declares and defines miscellaneous FIR optimizer utilities for constant extraction, default-kind conversion, MLIR type stringification, type-to-Fortran descriptions, type category/kind mapping, type-info lookup, derived-type metadata queries, LLVM constant/index generation, allocation sizing, integer casting, allocation-result classification, and presentable function names.

## Important APIs/data structures
Inline APIs include `toInt`, `fromDefaultKinds`, `mlirTypeToString`, `mlirFloatTypeToKind`, `mlirTypeToIntrinsicFortran`, `intrinsicTypeTODO`, `intrinsicTypeTODO2`, and `mlirTypeToCategoryKind`. Declared APIs include `lookupTypeInfoOp`, `getComponentLowerBoundsIfNonDefault`, `isRecordWithFinalRoutine`, `genConstantIndex`, `computeElementDistance`, `genAllocationScaleSize`, `integerCast`, `isNewAllocationResult`, and `getPresentableFunctionName`.

## Control flow
Inline helpers branch on MLIR/FIR type classes to map them into Fortran categories, kinds, and diagnostic strings. Unsupported cases terminate through `fir::emitFatalError`. Declared helpers support module symbol lookup, metadata queries, and conversion-time code generation.

## Dependencies
The header depends on FIR builder, TODO diagnostics, CUF attributes, FIR ops/types, fatal errors, default kinds, MLIR arith/func/builtin/function interfaces, LLVM containers/strings, and FIR codegen type conversion.

## Integration points
Intrinsic lowering, simplification passes, type conversion, runtime descriptor handling, and diagnostics use these utilities. Type-info lookups integrate with `NameUniquer::dropTypeConversionMarkers` behavior described in comments.

## Risks
Fatal unsupported-type paths can abort compilation if new type categories are not added. `intrinsicTypeTODO2` appears to print `type2` twice in the diagnostic, which may be intentional or a small reporting bug. Type-to-kind mappings must remain consistent with `KindMapping` and runtime ABI expectations.

## Test/build signals
Tests should cover type-category mapping for real, complex, integer, unsigned, logical, character, and record types; type-info lookup after type conversion markers; allocation-result memory effects; and generated LLVM index constants.
