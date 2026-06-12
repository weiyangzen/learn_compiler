# Research: sources/llvm-project/flang/include/flang/Evaluate/integer.h

## Purpose
This header implements fixed-width binary integer emulation for compile-time evaluation. It supports arbitrary configured bit widths and supplies Fortran integer and bit intrinsic semantics even when the host lacks a matching native type.

## Important APIs/data structures
`Integer<BITS, IS_LITTLE_ENDIAN, PARTBITS, PART, BIGPART, ALIGNMENT>` stores an integer as an array of unsigned parts. Result helper structs include `ValueWithOverflow`, `ValueWithCarry`, `Product`, `QuotientWithRemainder`, and `PowerWithErrors`.

Public APIs cover construction from C++ integers, masks (`MASKL`, `MASKR`), parsing (`Read`), signed/unsigned conversion, decimal/hex formatting, comparisons, bit predicates (`LEADZ`, `POPCNT`, `POPPAR`, `TRAILZ`, `BTEST`), host conversions, bit operations, shifts/rotates, signed/unsigned addition, subtraction, multiplication, division, `MODULO`, `DIM`, `SIGN`, and integer exponentiation.

## Control flow
Arithmetic is implemented as constexpr multi-part algorithms. Signed operations are layered on unsigned operations with two's-complement handling. Division uses bitwise long division. Power uses repeated squaring while accumulating division-by-zero, overflow, and zero-to-zero status.

## Dependencies
The header depends on bit population/leading-zero utilities, `common.h`, fixed-width integer headers, strings, and type traits.

## Integration points
`Real<>`, `Logical<>`, constants, scalar values, and BOZ handling all depend on `Integer<>`. Extern template declarations cover common Fortran integer widths and the x87 80-bit container.

## Risks
Correctness is sensitive to part sizing, endian layout, top-part masks, and C++ undefined behavior around signed shifts. The parser assumes digit locality for bases up to 36. Integer overflow flags must be interpreted by callers; many operations still return wrapped values.

## Test/build signals
Tests should cover small and large bit widths, signed boundary values, min-int negation, divide-by-zero, min-int divided by minus one, unsigned conversion truncation, shifts larger than width, `MOD` vs `MODULO` semantics, BOZ-like hex formatting, and constexpr compilation across supported hosts.
