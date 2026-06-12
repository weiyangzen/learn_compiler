# Research: sources/llvm-project/flang/unittests/Decimal/quick-sanity-test.cpp

## Purpose
This standalone test performs fast sanity checks for Flang decimal-to-float and float-to-decimal conversion. It verifies exact known decimal renderings and round-trips a representative set of IEEE single-precision values.

## Important APIs/Data Structures
- `Fortran::decimal::ConvertFloatToDecimal()` produces decimal strings, exponents, and lengths from `float`.
- `Fortran::decimal::ConvertDecimalToFloat()` parses the generated scientific notation back to `float`.
- `DecimalConversionFlags`, especially `AlwaysSign` and `Minimize`, control formatting.
- `RoundNearest` selects the rounding mode.
- The local `union u` exposes `float` bit patterns as `std::uint32_t`.

## Control Flow
`testDirect()` checks specific values such as signed zero, infinities, NaN, subnormal minimum, and large finite values against expected decimal text. `testReadback()` converts a float to decimal, appends an exponent when needed, parses it back, and checks bitwise/value equivalence with NaN handled specially. `main()` runs direct cases and several bounded loops over low values, powers of two, values near infinity, and stepped ranges.

## Dependencies
The file includes `flang/Decimal/decimal.h`, `llvm/Support/raw_ostream.h`, and C headers for formatting and string comparison. It is independent of GoogleTest and returns nonzero on failure.

## Integration Points
It is built by `Decimal/CMakeLists.txt` through `add_flang_nongtest_unittest`. It provides a quick regression signal for the Decimal library used by literal parsing and formatted output paths.

## Risks
The test compares floating values directly and handles NaN by self-comparison, so behavior depends on ordinary IEEE semantics. It mutates the conversion buffer to append exponents, which assumes generated strings point inside the supplied buffer for finite numeric cases.

## Test/Build Signals
The program prints the number of tests and failures. A zero exit status means the sampled decimal conversions round-trip and the explicit formatting expectations hold.
