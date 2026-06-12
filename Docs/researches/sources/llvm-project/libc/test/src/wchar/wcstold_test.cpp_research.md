# Research: sources/llvm-project/libc/test/src/wchar/wcstold_test.cpp

## Purpose
- Exercises `wcstold` parsing into `long double` across the supported long-double encodings, including decimal, hexadecimal, infinity, NaN, overflow, underflow, and end-pointer behavior.

## Important APIs/Data Structures
- `LlvmLibcWcstoldTest::run_test` centralizes input, expected consumed length, expected raw bits, and expected errno.
- `SELECT_CONST` maps expected constants for float64, x86 float80, or IEEE float128 long-double layouts.
- `LIBC_NAMESPACE::fputil::FPBits<long double>` is used to compare sign, exponent, mantissa, and raw storage.
- `LIBC_NAMESPACE::wcstold` is the parser under test.
- Local declarations: `class LlvmLibcWcstoldTest`

## Control Flow
- Each `TEST_F` calls `run_test`, which invokes `wcstold`, compares `str_end - inputString`, decomposes the result through `FPBits`, and checks errno via `ErrnoCheckingTest`.
- The cases are grouped by simple parsing, known float64/float80 failures, maximum values, subnormal and small-normal boundaries, complex hex literals, infinities, NaNs, malformed inputs, and signed zero.

## Dependencies
- Includes: `"src/__support/FPUtil/FPBits.h"`, `"src/__support/uint128.h"`, `"src/wchar/wcstold.h"`, `"test/UnitTest/ErrnoCheckingTest.h"`, `"test/UnitTest/Test.h"`, `<stddef.h>`
- Depends on the LLVM libc UnitTest framework when this is a test source.

## Integration Points
- Integrated by the surrounding LLVM libc CMake test or utility targets; this report intentionally does not infer unlisted parent configuration.

## Risks
- Expected bit patterns are architecture-sensitive; incorrect `LIBC_TYPES_LONG_DOUBLE_*` selection can make valid behavior look broken.
- The tests intentionally encode rounding-sensitive literals, so parser fallback and errno behavior must stay aligned with the selected representation.

## Test/Build Signals
- Unit-test entries: `LlvmLibcWcstoldTest.SimpleTest`, `LlvmLibcWcstoldTest.Float64SpecificFailures`, `LlvmLibcWcstoldTest.Float80SpecificFailures`, `LlvmLibcWcstoldTest.MaxSizeNumbers`, `LlvmLibcWcstoldTest.SubnormalTests`, `LlvmLibcWcstoldTest.SmallNormalTests`, `LlvmLibcWcstoldTest.ComplexHexadecimalTests`, `LlvmLibcWcstoldTest.InfTests`, `LlvmLibcWcstoldTest.NaNTests`
- Source length: 262 lines.
