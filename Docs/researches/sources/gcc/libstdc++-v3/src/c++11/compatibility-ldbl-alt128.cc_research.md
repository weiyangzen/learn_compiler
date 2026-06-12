# Research: sources/gcc/libstdc++-v3/src/c++11/compatibility-ldbl-alt128.cc

## Purpose
Implements old-ABI compatibility support for alternate 128-bit `long double` configurations, covering locale facets, numeric parsing/formatting, iostream/complex instantiations, and selected symbol aliases.

## Important APIs/data structures
- Uses `_GLIBCXX_USE_CXX11_ABI 0` and includes numeric/monetary locale instantiation headers plus `compatibility-ldbl-facets-aliases.h`.
- Defines out-of-line `numeric_limits<long double>` static data members.
- Specializes `__convert_to_v(const char*, long double&, ios_base::iostate&, const __c_locale&)`.
- Exports `locale::_Impl::_M_init_extra_ldbl128(bool)` and pulls in the C++11-ABI helper `__locale_Impl_init_extra_ldbl128(...)`.
- Adds explicit iostream and `complex<long double>` template instantiations plus hash aliases.

## Control flow
- Rejects non-128-bit-long-double builds at compile time.
- Numeric conversion uses `strtold_l` or `__strtold_l`, then normalizes overflow and malformed input to `failbit`.
- Locale initialization chooses placement-new into static buffers for classic locales or heap allocation otherwise, then optionally installs parallel dual-ABI facets through the callback helper.
- Finishes by forcing template instantiations and, on IEEE128 dual-ABI builds, defining additional alias exports for missing `num_get` symbols.

## Dependencies
- `<locale>`, `<limits>`, `<functional>`, `<istream>`, `<ostream>`, `<complex>`, `<cmath>`, and `<tr1/functional>`.
- Includes `../c++98/hash-long-double-tr1-aux.cc` for TR1 hash behavior.
- Controlled by `_GLIBCXX_LONG_DOUBLE_ALT128_COMPAT` and related ABI macros.

## Integration points
- Added to the top-level compatibility source list by `src/Makefile.am` and compiled with dedicated long-double flags.
- Cooperates with `compatibility-ldbl-alt128-cxx11.cc` for dual-ABI locale facet installation.
- Relies on `compatibility-ldbl-facets-aliases.h` to publish legacy locale-member aliases.

## Risks
- This is dense ABI repair code: locale layout, symbol names, long-double ABI mode, and dual-ABI interaction all have to line up exactly.
- Alias exports paper over historic inconsistencies, so cleanup is constrained by already-shipped binaries.
- Numeric conversion behavior depends on libc entry points that vary by platform/libc vintage.

## Test/build signals
- `src/Makefile.am` gives it a dedicated compile path with `LONG_DOUBLE_ALT128_COMPAT_FLAGS`.
- Validation should include alternate-128 locale creation, stream extraction/insertion of `long double`, and symbol export checks across IBM128 and IEEE128 configurations.
