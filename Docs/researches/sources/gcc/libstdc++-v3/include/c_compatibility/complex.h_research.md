# Research: sources/gcc/libstdc++-v3/include/c_compatibility/complex.h

## Purpose
This header bridges C and C++ complex-number support. It ensures C++ overloads from `<complex>` are available while still allowing the C library `<complex.h>` definitions when the language mode permits them.

## Important APIs/Data Structures
It does not declare new types itself. The important exported surfaces are the contents of `<complex>` and, conditionally, the underlying C library `<complex.h>`.

## Control Flow
After the include guard and `<bits/c++config.h>`, the file includes `<complex>` inside `extern "C++"` for C++11 and later. In strict ANSI C++11-and-later modes it intentionally does not include the C library `<complex.h>` to avoid the issue referenced by PR 82417. Otherwise, if `_GLIBCXX_HAVE_COMPLEX_H` is set, it uses `#include_next <complex.h>` and then undefines the `complex` macro when `_GLIBCXX_COMPLEX` is defined to preserve C++03 usability as noted by PR56111.

## Dependencies
Direct dependencies are `<bits/c++config.h>`, `<complex>`, and conditionally the next `<complex.h>` from the system include chain.

## Integration Points
This is the entry point when C-style code includes `<complex.h>` in a C++ translation unit. It mediates between libstdc++'s `<complex>` and the platform C complex header.

## Risks
Behavior changes with language mode, strictness, and system-header availability. The `complex` macro cleanup is deliberate but fragile because it depends on how the underlying C library spells its complex support. Cross-platform differences in `<complex.h>` can therefore leak through this wrapper.

## Test/Build Signals
Compile tests should cover strict and non-strict modes, and both modern and legacy language levels. Successful builds depend on `_GLIBCXX_HAVE_COMPLEX_H` and the host C library being consistent with the wrapper's expectations.
