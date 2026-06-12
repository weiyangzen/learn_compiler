# Research: sources/gcc/libquadmath/math/logbq.c

## Purpose
Implements the floating-point `logbq` operation, returning the exponent as a quad value instead of an integer.

## Important APIs/Data Structures
- `__float128 logbq(__float128 x)`: exported exponent-valued routine.
- `GET_FLT128_WORDS64`: raw bit extractor.
- Uses `fabsq` and `__builtin_clzll` for subnormal normalization.

## Control Flow
- Extracts the absolute-value high and low words.
- Zero returns `-1.0 / fabsq(x)`, producing `-inf` with the expected divide-by-zero behavior.
- Infinities and NaNs return `x * x`.
- Normal values return `exponent - 16383`.
- Subnormals are normalized with leading-zero counts so the returned exponent matches the value as if normalized.

## Dependencies
- Includes `quadmath-imp.h`.

## Integration Points
- Complements `ilogbq`; callers choose between floating-point and integer exponent forms.
- The comment notes it exists largely for IEEE test-suite compatibility.

## Risks
- The file itself says "Not recommend. Use ilogb instead," so it may receive less direct attention despite being externally visible.
- Subnormal adjustment relies on correct `clz` behavior and exact bias constants.

## Test/Build Signals
- The comment explicitly references passing the IEEE test suite.
- Tests should cover zero, subnormals, normals, infinities, and NaNs, and should compare against `ilogbq` where semantics overlap.
