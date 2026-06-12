# Research: sources/gcc/libstdc++-v3/testsuite/27_io/basic_ostream/inserters_arithmetic/char/hexfloat.cc

## Purpose
- Checks formatted insertion of arithmetic values, including locale/facet formatting, edge cases, and
  failure propagation. Targets hexadecimal floating-point formatting. This is a runtime test driven
  by `main()` and testsuite assertions.

## Important APIs/Data Structures
- Uses `str()` accessors/mutators to inspect or replace the stream buffer sequence.
- Exercises formatted arithmetic insertion through `operator<<`, often coupled with manipulators such
  as `hexfloat`, `setprecision`, or case flags.
- Representative asserted conditions include `os && std::stod(os.str()) == d`; `os.str().substr(0, 2)
  == "0x"`; `os.str().find('p') != std::string::npos`.

## Control Flow
- Defines helper test routines: `test01()`, `test02()`.
- `main()` executes the test routines and relies on `VERIFY`/`static_assert` checks to encode pass-
  fail conditions.

## Dependencies
- Includes: `<iomanip>`, `<sstream>`, `<string>`, `testsuite_hooks.h`.
- Uses the libstdc++ testsuite harness via `testsuite_hooks.h`, primarily for `VERIFY` assertions.

## Integration Points
- Anchored to standard wording or issue references noted in comments: `test the hexadecimal floating
  point inserters (facet num_put)`.
- Integrates with the GCC libstdc++ testsuite harness instead of standalone production code.

## Risks
- Contains explicit expected-failure metadata, so platform-specific library or runtime differences are
  already known to affect the result.
- Formatted numeric output is locale-, facet-, and platform-sensitive; precision or spelling changes
  can break exact-string assumptions.

## Test/Build Signals
- Dejagnu directive: `{ dg-do run { target c++11 }`.
- Dejagnu directive: `{ dg-require-string-conversions "" }`.
- Dejagnu directive: `{ dg-xfail-run-if "broken long double IO" { newlib_broken_long_double_io }`.
- Conditional compilation/feature probes mention: `_GLIBCXX_HAVE_STRTOLD`,
  `_GLIBCXX_HAVE_BROKEN_STRTOLD`.
- Runtime success is primarily expressed through `VERIFY(...)` assertions.
