# Research: sources/gcc/libstdc++-v3/src/c++98/complex_io.cc

## Purpose
This file emits explicit stream insertion and extraction instantiations for `std::complex<T>` I/O operators. It centralizes those symbols in the library and also provides long-double compatibility aliases when needed.

## Important APIs/Data Structures
- Explicit template instantiations are provided for `operator>>` and `operator<<` on `complex<float>`, `complex<double>`, and `complex<long double>` with `char` streams.
- Equivalent `wchar_t` stream instantiations are emitted when `_GLIBCXX_USE_WCHAR_T` is enabled.
- Under `_GLIBCXX_LONG_DOUBLE_COMPAT`, the `_GLIBCXX_LDBL_COMPAT` macro creates weak symbol aliases from long-double complex I/O symbols to the double-based compatibility names.

## Control Flow
- There is no runtime algorithm here; the file acts at template-instantiation and symbol-emission time.
- The only conditional flow is compile-time feature gating for wide-character and long-double compatibility support.

## Dependencies
- Includes `<complex>`.
- Depends on `_GLIBCXX_USE_WCHAR_T` and `_GLIBCXX_LONG_DOUBLE_COMPAT` for optional symbol emission.

## Integration Points
- Supports `<complex>` streaming operators used by iostream clients.
- Participates in the ABI-compatibility layer for long-double mode by publishing weak aliases.

## Risks
- Removing or changing these instantiations can shift symbol ownership and break older binaries.
- The long-double compatibility aliases are particularly delicate because they intentionally collapse different symbol spellings onto shared implementations.

## Test/Build Signals
- Symbol-level validation matters more than runtime branch coverage because the file is mostly explicit instantiation.
- Wide-character and long-double compatibility builds should be tested separately from the narrow/default path.
