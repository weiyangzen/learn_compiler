# Research: sources/gcc/libgfortran/m4/powu.m4

## Purpose
- Generates support routines for the intrinsic power operator `**` when the exponent type is unsigned and arithmetic is modulo the result type.

## Important APIs/Data Structures
- Exports `pow_<rtype_code>_<atype_code>` and defines a local helper `power_simple_<rtype_code>_<atype_code>`.
- Uses exponentiation by squaring and a computed mask `(-1)/2` to bound odd-base exponent handling.
- The file header notes its 2025 introduction for unsigned semantics.

## Control Flow
- `power_simple_*` performs plain binary exponentiation for nonnegative exponents.
- The public wrapper handles trivial cases (`n == 0`, `x == 0`), special odd-base masking, and a size-based overflow-to-zero shortcut when `n` exceeds the bit width.
- Even and odd bases take slightly different paths to preserve the intended modulo behavior.

## Dependencies
- Depends on `libgfortran.h` and `iparm.m4` for type selection and symbol naming.
- Emission is guarded by `HAVE_<rtype>` and `HAVE_<atype>`.

## Integration Points
- Complements `pow.m4` by covering unsigned exponent families introduced in newer libgfortran support.
- Supplies generated runtime helpers that frontend-lowered power operations can call directly.

## Risks
- The modulo-arithmetic corner-case logic is compact and new compared with older templates, so it is a likely maintenance hotspot.
- The bit-width-based `n > sizeof(x) * 8` shortcut is type-size sensitive and should stay aligned with the result type, not just the exponent type.

## Test/Build Signals
- Tests should target zero bases, large unsigned exponents, and odd/even bases where the wrapper chooses different branches.
- Build success confirms newer unsigned-type support and associated feature macros are active.
