# Research: sources/gcc/libstdc++-v3/testsuite/20_util/to_chars/float128_c++23.cc

## Purpose
This file is a C++23 runtime test for `std::to_chars` and `std::from_chars` on `std::float128_t`. It checks that libstdc++ can serialize and parse representative binary128 values across default, fixed, scientific, general, and hexadecimal formats, including extreme finite values and standard mathematical constants.

## Important APIs/Data Structures
- `test(std::chars_format fmt = std::chars_format{})`: single driver routine parameterized by format.
- Local `std::float128_t tests[]`: coverage set containing `denorm_min`, `min`, zero, a negative integral value, a decimal literal, multiple `std::numbers` constants, and `max`.
- `std::to_chars` and `std::from_chars` for `std::float128_t`.
- `std::numeric_limits<std::float128_t>` and `std::numbers::*_v<std::float128_t>`.
- `VERIFY` assertions from `testsuite_hooks.h`.

## Control Flow
The file conditionally compiles its test body only when `__STDCPP_FLOAT128_T__` is available and the target advertises either IEEE binary128 `long double` support or float128 math support. Inside that guard:
1. `test(fmt)` initializes the fixed set of `float128` values.
2. For each value `u`, it calls `std::to_chars` using either the default overload or the explicit-format overload.
3. It verifies `ec1 == std::errc()`.
4. In `fixed` mode only, it probes buffer-boundary behavior:
   - exact-length buffer should succeed
   - one-byte-shorter buffer should fail
5. It parses the produced text back with `std::from_chars`, mapping default formatting to `chars_format::general`.
6. It verifies parse success, full input consumption, and exact equality `u == v`.
7. For explicit formats, it repeats formatting with precision `90`, parses again, and checks equality, except for a special fixed-format subnormal window where values between `0` and `1e-6` are expected to parse back as zero after heavy truncation.

`main()` calls `test()` for:
- default format
- `fixed`
- `scientific`
- `general`
- `hex`

If the compile-time feature guard is false, `main()` does nothing.

## Dependencies
- Standard headers: `<charconv>`, `<stdfloat>`, `<limits>`, `<numbers>`.
- GCC testsuite support: `<testsuite_hooks.h>`.
- DejaGnu directives:
  - `{ dg-do run { target c++23 } }`
  - `{ dg-require-effective-target ieee_floats }`
  - `{ dg-require-effective-target size32plus }`
  - `{ dg-add-options ieee }`
  - `{ dg-xfail-run-if "from_chars limited to double-precision" { aarch64-*-vxworks* aarch64-*-rtems* } }`

The xfail annotation documents an integration constraint: some targets still parse only to double precision in `from_chars`, which would break this round-trip test even if formatting works.

## Integration Points
- Hooks directly into libstdc++'s binary128 `charconv` implementation and its `stdfloat` exposure.
- Couples formatting and parsing behavior: this is not only a formatter test, but a round-trip contract test for `float128`.
- Uses `std::numbers` constants as stable, nontrivial inputs that exercise longer decimal outputs and different exponent regions.
- The target guards align this test with toolchain configuration macros and backend float support rather than pure library headers alone.

## Risks
- Exact equality after parse is strict for binary128 and can expose either formatter or parser defects; failures may be platform-specific rather than universally reproducible.
- The special-case acceptance of zero for tiny fixed-format positive values highlights a known precision-loss corner in the chosen precision-90 path.
- Large stack buffers (`char str1[10000], str2[10000]`) assume ample runtime stack and avoid dynamic allocation, but reflect that binary128 fixed formatting can be very long.
- Because unsupported targets compile out the body, a passing run there does not prove binary128 support; it only proves the guard prevented execution.

## Test/Build Signals
- Requires C++23 plus `stdfloat` support and appropriate binary128 target macros.
- Success signal is all `VERIFY` checks passing at runtime.
- The fixed-format subtest explicitly checks buffer sizing semantics, so regressions can appear as either wrong text, parse mismatch, or wrong `errc` on truncated buffers.
- The DejaGnu xfail line is an important build signal: some target failures are expected until `from_chars` exceeds double-precision limitations there.
