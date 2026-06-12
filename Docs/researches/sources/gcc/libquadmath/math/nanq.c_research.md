# Research: sources/gcc/libquadmath/math/nanq.c

## Purpose
Constructs a quiet quad-precision NaN value.

## Important APIs/Data Structures
- `__float128 nanq(const char *tagp)`: exported constructor.
- `ieee854_float128`: union used to populate the exponent and quiet-NaN bitfields directly.

## Control Flow
- Initializes the union to zero.
- Sets the exponent field to all ones and the quiet-NaN discriminator bit.
- Returns the resulting `__float128` value.

## Dependencies
- Includes `quadmath-imp.h`.

## Integration Points
- Provides a local `nan` constructor for quad users that need a NaN value without depending on generic libc helpers.

## Risks
- The payload argument is currently ignored; the in-source `FIXME` notes this limitation explicitly.
- Representation correctness depends on `ieee854_float128` matching the target quad format.

## Test/Build Signals
- The file is extremely small and contains no validation logic; tests should at minimum assert that the result is a quiet NaN.
- The `FIXME` comment is the main maintenance signal in the file.
