# Research: sources/llvm-project/flang/include/flang/Runtime/character.h

## Purpose
Declares runtime support for Fortran `CHARACTER` operations, including concatenation, scalar and array comparisons, append/pad helpers, and character intrinsic procedures.

## Important APIs/Data Structures
- Template `CharacterScalarCompare<CHAR>` with extern instantiations for `char`, `char16_t`, and `char32_t`.
- Concatenation APIs: `CharacterConcatenate` and ASCII scalar `CharacterConcatenateScalar1`.
- Comparison APIs: `CharacterCompareScalar`, `CharacterCompareScalar1/2/4`, and array-producing `CharacterCompare`.
- Scalar ASCII helpers: `CharacterAppend1` and `CharacterPad1`.
- Intrinsic APIs: `Adjustl`, `Adjustr`, `LenTrim*`, `Repeat`, `Trim`, `FCString`, `CharacterMax`, `CharacterMin`, `Index*`, `Scan*`, `Verify*`, `Tokenize`, `TokenizePositions`, and `Split*`.

## Control Flow
Lowered code passes descriptors or scalar buffers to the matching runtime entry. Descriptor-result intrinsics establish and allocate their result descriptors. Scalar specialized APIs avoid descriptor overhead for common ASCII cases. Comparisons pad shorter operands with blanks before returning ordering or building logical results.

## Dependencies
Includes `entry-names.h`, `<cstddef>`, and `<cstdint>`. Relies on `Descriptor` for array, allocatable, and result-returning character operations.

## Integration Points
Used by lowering for `CHARACTER` concatenation expressions, comparison operators and LGE/LGT/LLE/LLT lowering, character intrinsics, and C-string conversion. It integrates with allocatable character descriptors for concatenation accumulation and with descriptor allocation for intrinsic results.

## Risks
Character kind handling must match between operands. Length semantics are central: blank padding, truncation, allocation, and hidden result lengths can easily diverge from Fortran requirements. Descriptor-based APIs may terminate on nonconforming inputs, so lowering must provide conforming descriptors.

## Test/Build Signals
Tests should cover kinds 1/2/4, scalar and array comparisons with unequal lengths, concatenation into allocatable scalars and arrays, trim/adjust/repeat, index/scan/verify with `BACK=`, tokenization, and split positions. Build signals include extern template linkage for all supported character kinds.
