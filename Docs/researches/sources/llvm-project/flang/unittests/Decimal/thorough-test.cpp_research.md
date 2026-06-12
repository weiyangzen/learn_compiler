# Research: sources/llvm-project/flang/unittests/Decimal/thorough-test.cpp

## Purpose
This standalone decimal test exhaustively walks single-precision bit patterns and verifies that decimal rendering followed by decimal parsing returns the original value. It is the slow, high-coverage companion to the quick sanity test.

## Important APIs/Data Structures
- `ConvertFloatToDecimal()` and `ConvertDecimalToFloat()` are the core conversion APIs under test.
- `DecimalConversionFlags` uses the normal mode and `Minimize`.
- `RoundNearest` drives both formatting and parsing.
- `static constexpr int incr{1}` makes the loop visit every pattern in the configured range.
- `union u` maps between raw `std::uint32_t` bits and `float`.

## Control Flow
`main()` iterates raw float bit patterns from zero through just past positive infinity. For each value it runs `testReadback()` for positive and, when enabled, negative values. With minimization enabled, it repeats those checks under the `Minimize` flag. `testReadback()` prints progress, generates a decimal, appends an exponent for numeric strings, reparses the value, and records any mismatch.

## Dependencies
The file includes the Decimal API, LLVM raw streams, and C formatting/string headers. It does not use GoogleTest; success or failure is conveyed by the process exit code.

## Integration Points
The executable is declared in `Decimal/CMakeLists.txt` and targets the Decimal library behavior that affects Fortran literal reading, constant folding, and runtime formatting expectations.

## Risks
Runtime cost is intentionally high because `incr` is one and both signed/minimized variants are enabled. The progress and failure paths call `failed()` multiple times in some branches, so failure counts can be inflated for a single bad conversion.

## Test/Build Signals
The program prints progress to stderr and a final test/failure count to stdout. A zero exit status is a strong signal that single-precision decimal conversion round-trips across the exhaustive tested domain.
