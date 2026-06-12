# Research: sources/llvm-project/flang/include/flang/Optimizer/OpenACC/Support/FIROpenACCTypeInterfaces.h

## Purpose
`FIROpenACCTypeInterfaces.h` declares external type interface models that adapt FIR types to MLIR OpenACC pointer-like, mappable, and reducible type interfaces.

## Important APIs/data structures
`OpenACCPointerLikeModel<T>` implements pointer-like operations such as element type lookup, pointee category detection, allocation/free/copy/load/store/cast generation, and device-data checks. `OpenACCMappableModel<T>` implements mapping operations such as variable pointer extraction, size/offset computation, unknown dimension checks, bound generation, type categorization, private variable info, private init/destroy, copy, combiner generation, and device-data checks. `OpenACCReducibleLogicalModel` maps FIR logical reductions to atomic RMW kinds.

## Control flow
After registration, generic OpenACC recipe and mapping code dispatches through these interfaces to generate FIR-aware allocation, copy, bounds, reduction, and privatization code for concrete FIR types.

## Dependencies
The header depends on FIR type declarations and MLIR OpenACC interfaces. Several methods use MLIR builders, data layout, typed interface values, and OpenACC variable/reduction attributes.

## Integration points
These models are needed by OpenACC privatization, firstprivate/reduction recipe generation, data mapping, and device-data recognition. They complement the operation interface models in `FIROpenACCOpsInterfaces.h`.

## Risks
Size, offset, and bounds generation must match FIR descriptor and sequence semantics. Incorrect `genCopy`, `generateCombiner`, or private init/destroy behavior can miscompile OpenACC data-sharing and reductions.

## Test/build signals
Compile-time coverage comes from OpenACC support implementation files. Runtime tests should cover scalar, array, descriptor, logical reduction, private, firstprivate, and reduction mappings for FIR types.
