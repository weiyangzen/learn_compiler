# Research: sources/gcc/libquadmath/strtod/strtoflt128.c

## Purpose
Instantiates the generic `strtod_l.c` parser template for the `__float128` target type and exports `strtoflt128`.

## Important APIs/data structures
- Template macro bindings:
  - `FLOAT` -> `__float128`
  - `FLT` -> `FLT128`
  - `MPN2FLOAT` -> `mpn_construct_float128`
  - `FLOAT_HUGE_VAL` -> `HUGE_VALQ`
  - `SET_MANTISSA(...)` for NaN payload injection
- `__float128 strtoflt128(const char *nptr, char **endptr)`

## Control flow
- Sets up the type-specific macro environment expected by `strtod_l.c`.
- Includes `strtod_l.c`, which generates `____STRTOF_INTERNAL`.
- Exports `strtoflt128` as a thin wrapper calling the generated internal parser with grouping disabled (`0`).

## Dependencies
- `strtod_l.c`
- `ieee854_float128` layout and `HUGE_VALQ`
- `mpn_construct_float128` from `mpn2flt128.c`

## Integration points
- Publicly declared in `quadmath.h`.
- Bridges the generic parser template to the concrete quadmath ABI.

## Risks
- Template instantiation files are easy to break with macro drift; small edits can alter the entire parser contract.
- `SET_MANTISSA` directly manipulates NaN fields and therefore depends on the exact internal union layout.

## Test/build signals
- Successful linkage of `strtoflt128` plus passing parser tests confirms the template instantiation remains coherent.
- Changes here usually need revalidation of all `strtod_l.c` behavior, not just wrapper tests.
