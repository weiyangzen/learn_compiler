# Research: sources/llvm-project/flang/include/flang/Lower/ConvertConstant.h

## Purpose
This header declares lowering for compile-time evaluate constants to FIR extended values and globals. It supports scalar constants, arrays, character/derived constants, dense global initialization, and structure constructor literals.

## Important APIs/Data Structures
`ConstantBuilder<T>::gen()` lowers `evaluate::Constant<T>` into `fir::ExtendedValue`. `convertConstant()` is a templated wrapper. `tryCreatingDenseGlobal()` attempts to create a `fir.global` with dense attribute initialization. `genInlinedStructureCtorLit()` lowers special structure constructor literals into read-only memory.

## Control Flow
Callers choose whether big constants should be outlined to read-only globals. Dense global creation succeeds only for non-empty rank-one numerical or logical constants; otherwise it returns null and callers fall back to other initialization strategies.

## Dependencies
The header depends on evaluate constants, lowering support utilities, FIR box value and builder APIs, and CUF data attributes for optional CUDA metadata on globals.

## Integration Points
Variable initialization, global definition, expression lowering, runtime type info generation, and constant folding output all use these helpers to materialize values in FIR.

## Risks
Global initializer regions cannot contain general memory-manipulating code, so `outlineBigConstantsInReadOnlyMemory` must be chosen carefully. Dense attribute eligibility is narrow. Derived type descriptor data may not be standard Fortran constant expressions but still must be emitted as read-only data.

## Test/Build Signals
Tests should cover scalar, character, array, logical/numeric dense globals, derived structure constructors, big constant outlining, global initializer contexts, and CUDA data attributes.
