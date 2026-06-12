# Research: sources/llvm-project/libc/test/src/stdlib/StrfromTest.h

## Purpose
`sources/llvm-project/libc/test/src/stdlib/StrfromTest.h` is the shared floating-to-string conformance harness for `strfromf`, `strfromd`, and `strfroml`. It validates exact strings, return lengths, buffer truncation, special values, and overflow reporting across input types.

## Important APIs/Data Structures
Important APIs include `template <typename InputT> class StrfromTest`, `FunctionT = int (*)(char *, size_t, const char *, InputT)`, `ASSERT_STREQ_LEN`, and the `STRFROM_TEST(InputType, name, func)` macro. The fixture derives from `ErrnoCheckingTest` and uses `FPBits` for special values.

## Control Flow
Macro-generated tests call high-level methods for decimal fixed, decimal exponent, automatic, and hexadecimal formats. Those methods dispatch with `if constexpr` for float, double, and long double and also cover malformed format strings, insufficient buffers, Inf/NaN formatting, and an `INT_MAX`-sized precision overflow path.

## Dependencies
Dependencies are `CPP/type_traits`, `FPUtil/FPBits`, architecture/property macros, `ErrnoCheckingTest`, `ErrnoSetterMatcher`, and the unit-test framework. CMake may add `LIBC_COPT_FLOAT_TO_STR_REDUCED_PRECISION` for dyadic or Float320 backends.

## Integration Points
It integrates with the three concrete `strfrom*` wrapper files and indirectly with libc's printf/float-to-string backend. Architecture macros select long-double expectations for x86 float80, float64, or float128 formats.

## Risks
Risks are high precision and architecture sensitivity: exact expected strings depend on long-double representation and selected conversion backend. Reduced-precision configurations intentionally skip some very long exact decimal cases, so coverage differs by build.

## Test/Build Signals
Build signal: all type-specific instantiations compile under the selected long-double and backend macros. Test signal: return counts, stored strings, truncation behavior, errno failure on count overflow, and special-value spelling match the expected matrix.
