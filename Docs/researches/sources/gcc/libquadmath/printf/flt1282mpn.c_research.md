# Research: sources/gcc/libquadmath/printf/flt1282mpn.c

## Purpose
This file implements `mpn_extract_flt128`, which converts an IEEE-854 binary128 floating-point value into an mpn limb array representing the significand together with a separate exponent and sign. It is effectively an `frexp`-style decomposition for the multi-precision formatting/parsing layer.

## Important APIs/Data Structures
- `mp_size_t mpn_extract_flt128 (mp_ptr res_ptr, mp_size_t size, int *expt, int *is_neg, __float128 value)`.
- `ieee854_float128 u`: raw field access to sign, exponent, and mantissa words.
- Compile-time limb-width split:
  - `BITS_PER_MP_LIMB == 32`
  - `BITS_PER_MP_LIMB == 64`
- Local constant `NUM_LEADING_ZEROS`: tracks padding bits in the top limb because `FLT128_MANT_DIG` does not fill an exact number of limbs.

## Control Flow
1. Decode sign and unbiased exponent from the binary128 fields.
2. Copy mantissa words into the output limb array according to the limb width.
3. If the exponent field is zero:
   - if all mantissa limbs are zero, treat the number as zero and set exponent `0`;
   - otherwise normalize the denormal significand by counting leading zeros, shifting limbs, and adjusting `*expt`.
4. If the exponent field is nonzero, set the implicit leading significand bit in the top limb.
5. Return the limb count `N` for the chosen limb size.

## Dependencies
- `<float.h>`, `<math.h>`, `<stdlib.h>`
- `gmp-impl.h`
- quadmath support type `ieee854_float128`
- `count_leading_zeros` from `longlong.h`

## Integration Points
- This is an entry point from binary128 values into the mpn decimal-conversion subsystem.
- Its output format is consumed by routines that multiply/divide by power-of-ten tables from `fpioconst.c`.
- It complements a reverse constructor function declared in `gmp-impl.h` (`mpn_construct_float128`).

## Risks
- The logic is highly representation-specific and assumes IEEE-854 binary128 field ordering from `quadmath-imp.h`.
- Separate code paths for 32-bit and 64-bit limbs must stay behaviorally aligned.
- The zero test for denormals assumes `N <= 4`; that is true in current configurations but is a baked-in structural assumption.

## Test/Build Signals
- Build signal: configuration must provide the expected binary128 union layout and `count_leading_zeros`.
- Functional signal: test normal values, signed zero, denormals, and large exponents on both 32-bit-limb and 64-bit-limb builds if available.
- Integration signal: formatting of subnormal `__float128` values is a good end-to-end test of this extraction code.
