# Research: sources/llvm-project/flang/include/flang/Optimizer/Builder/Character.h

## Purpose
`Character.h` declares FIR builder helpers for lowering Fortran CHARACTER operations, including assignment, substring, concatenation, padding, boxing/unboxing, temporaries, kind conversion, and character procedure tuples.

## Important APIs/Data Structures
- `fir::factory::CharacterExprHelper` owns a `FirOpBuilder` and location for character IR generation.
- Methods generate copy, padding, substring bases, blank constants, scalar assignment, concatenation, extrema, LEN_TRIM, boxchar creation/unboxing, character temporaries, singleton code conversions, and descriptor length reads.
- Static helpers classify character scalar/array/literal types and extract kind/character types.
- Free helpers build/extract character procedure tuples and convert character kind.

## Control Flow
Character lowering methods typically normalize input into `CharBoxValue`/`CharArrayBoxValue`, allocate temporaries when a value must be addressable, copy overlapping assignments safely, compute lengths from types or descriptors, and generate elemental address/load/store operations for character data.

## Dependencies
The header depends on FIR box values, low-level intrinsics, runtime character helpers, FIR builder declarations, and FIR character/box types through included builder headers.

## Integration Points
Expression lowering, intrinsic lowering, procedure argument lowering, and runtime call generation use this helper whenever CHARACTER values need FIR representation. `BoxValue.h` enforces that character metadata is carried in character-specific boxes.

## Risks
Character length handling is central and can come from type, explicit value, boxchar, or descriptor. Overlapping assignment, substring bounds, kind conversion, and treating character arrays as scalar storage are easy to get wrong. Some cleanup helpers are marked transitional.

## Test/Build Signals
Tests should cover scalar assignment with padding/truncation, overlapping substrings, concatenation, min/max, LEN_TRIM, boxchar calls, character arrays as scalars, dynamic lengths, descriptor length reads, character procedure dummy arguments, and kind conversion.
