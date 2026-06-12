# Research: sources/gcc/libstdc++-v3/testsuite/20_util/to_chars/float16_c++23.cc

## Purpose
This file is a C++23 runtime test for `std::to_chars` and `std::from_chars` on 16-bit floating formats exposed through `<stdfloat>`. It exhaustively iterates every 16-bit bit pattern for `std::float16_t` and `std::bfloat16_t`, comparing formatting behavior against a `float32` reference conversion and validating round-trip parsing back to the original bit representation.

## Important APIs/Data Structures
- `template<typename T> test(std::chars_format fmt = std::chars_format{})`: generic driver shared by `float16_t` and `bfloat16_t`.
- `union U { unsigned short s; T f; }`: bit-cast-like helper used to enumerate every possible 16-bit payload as a floating value and to compare parsed results by raw bits.
- `std::to_chars` for both `T` and `std::float32_t(T)` reference values.
- `std::from_chars` into `v.f`.
- `std::isnan` to allow NaN payload differences while still accepting NaN round-trips semantically.
- `VERIFY` from `testsuite_hooks.h`.

## Control Flow
`main()` conditionally runs the template for each available type:
- if `__STDCPP_FLOAT16_T__` is defined: test `std::float16_t`
- if `__STDCPP_BFLOAT16_T__` is defined: test `std::bfloat16_t`

For each selected type, `test(fmt)`:
1. Allocates three fixed-size buffers.
2. Iterates `i` from `0` through every `unsigned short` bit pattern.
3. Reinterprets `i` as a value `u.f` via the union.
4. Formats `u.f` with `std::to_chars` using either default or explicit `fmt`.
5. Formats `std::float32_t(u.f)` the same way into a second buffer.
6. Verifies both calls succeed.
7. In `fixed` mode only, checks exact-length success and one-byte-short failure using `str3`.
8. Parses the original textual result back into `v.f`, using `general` when the output came from the default overload.
9. Verifies parse success, full consumption, and either exact bit preservation (`u.s == v.s`) or NaN-to-NaN preservation when bit equality is not expected.

The `float32` conversion result is generated for every input but not asserted against `str1`; it functions as an inspection/debug reference rather than an enforced oracle in the current source.

## Dependencies
- Standard headers: `<charconv>`, `<stdfloat>`, `<iostream>`, `<cmath>`.
- GCC testsuite support: `<testsuite_hooks.h>`.
- DejaGnu directives:
  - `{ dg-do run { target c++23 } }`
  - `{ dg-require-effective-target ieee_floats }`
  - `{ dg-require-effective-target size32plus }`
  - `{ dg-add-options ieee }`

The actual execution path depends on compiler support macros for `float16_t` and/or `bfloat16_t`.

## Integration Points
- Exercises libstdc++ `charconv` support for new C++23 `<stdfloat>` scalar types.
- Connects formatting and parsing semantics across all 65,536 raw bit patterns per enabled type, giving this test strong integration coverage for normals, subnormals, signed zeros, infinities, and NaNs.
- Uses `std::float32_t` formatting as a nearby wider-type comparison aid, which is useful when diagnosing whether 16-bit output diverges unexpectedly from widened behavior.

## Risks
- Exhaustive raw-bit iteration is strong coverage but can be expensive on slower targets, especially when both `float16_t` and `bfloat16_t` are enabled across five formatting modes each.
- The union-based representation assumption is practical in this testsuite context but tightly coupled to compiler behavior and target layout expectations.
- NaN payload canonicalization differences are intentionally tolerated, so payload-preservation regressions would not be caught as long as the result remains NaN.
- The generated `float32` reference string is not compared against the 16-bit output, which means the apparent cross-check is observational only.

## Test/Build Signals
- Requires C++23, IEEE floating support, and target macros enabling one or both 16-bit standard float types.
- Pass/fail signal is runtime `VERIFY` success across exhaustive enumeration.
- The test checks three behavior classes:
  - formatting succeeds for every bit pattern
  - fixed-mode buffer truncation reports failure correctly
  - parsing round-trips exact bits except for NaN equivalence cases
