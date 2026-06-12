# Research: sources/llvm-project/libc/src/__support/macros/properties/complex_types.h

## Purpose
Defines complex floating-type property macros by combining public cfloat typedef availability with core type properties.

## Important APIs/Data Structures
- Includes cfloat16 and cfloat128 public type headers.
- Defines `LIBC_TYPES_CFLOAT128_IS_NOT_COMPLEX_LONG_DOUBLE` when cfloat128 exists and is not complex long double.

## Control Flow
- The cfloat16 and cfloat128 availability macros come from the included public headers.
- Only the cfloat128 distinction has active conditional logic in this file.

## Dependencies
- Depends on `include/llvm-libc-types/cfloat128.h`, `cfloat16.h`, and `types.h`.

## Integration Points
- Consumed by `complex_type.h` to decide which complex trait specializations to define.
- Keeps complex-type detection close to floating-type property detection.

## Risks
- Header guard spelling uses `CTYPES` rather than the filename's `COMPLEX_TYPES`, which is harmless but worth preserving carefully.
- Changes to public cfloat typedef macros directly affect trait availability downstream.

## Test/Build Signals
- Build tests should cover configurations with and without cfloat16/cfloat128 support.
- Type trait instantiation should confirm cfloat128 distinction from complex long double when expected.
