# Research: sources/llvm-project/compiler-rt/lib/builtins/fp_trunc.h

## Purpose
Parameterization header for generic high-precision to low-precision floating-point conversion implementations.

## Important APIs/Data Structures
Defines source/destination typedefs, representation typedefs, constants, extraction helpers, `construct_dst_rep`, and `dstFromRep` according to source/destination macro pairs. It covers standard formats and special handling needed for destinations such as Intel 80-bit where significand fraction bits differ from total significand bits.

## Control Flow
Preprocessor control flow selects the source and destination format contract. Inline helpers bitcast source/destination values and construct packed destination representations from sign, exponent, and significand fields.

## Dependencies
Includes `int_lib.h` and depends on `int_types.h` data types made available through that header. It is consumed by `fp_trunc_impl.inc`.

## Integration Points
Concrete truncation builtins define macros such as source/destination precision before including this header through the implementation file.

## Risks
All downstream conversion correctness depends on matching macro definitions to actual ABI floating formats. 80-bit and quad paths are especially sensitive to field-size constants and endianness assumptions.

## Test/Build Signals
Build signal is concrete truncation builtins compiling with their macro configuration. Tests should verify each configured source/destination pair, including exact truncations, exponent overflow/underflow, signed zero, NaN payloads, and any 80-bit destination path.
