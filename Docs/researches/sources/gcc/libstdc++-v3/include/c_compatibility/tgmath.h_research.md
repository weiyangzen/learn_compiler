# Research: sources/gcc/libstdc++-v3/include/c_compatibility/tgmath.h

## Purpose
This header supports the C type-generic math header spelling `<tgmath.h>` in C++ mode.

## Important APIs/Data Structures
For C++11 and later it includes `<cmath>` and `<complex>` so overloaded C++ math functions are available, then it includes the next system `<tgmath.h>` inside `extern "C++"`.

## Control Flow
The implementation is guarded by `_GLIBCXX_TGMATH_H`. It includes `<bits/c++config.h>`, and for C++11+ it pulls in `<cmath>`, wraps `<complex>` and the next `<tgmath.h>` in `extern "C++"`, then stops.

## Dependencies
Direct dependencies are `<bits/c++config.h>`, `<cmath>`, `<complex>`, and the next system `<tgmath.h>`.

## Integration Points
This file is the adapter for code that expects C's type-generic math macros while compiling as C++. It relies on the C++ overload sets to make the type-generic behavior meaningful.

## Risks
The header depends heavily on how the host C library implements `<tgmath.h>` and how those macros interact with C++ overload resolution. Cross-toolchain behavior can therefore differ.

## Test/Build Signals
Compile tests should include `<tgmath.h>` with both real and complex operands in C++11+ modes. Toolchain diversity matters because the system `tgmath` implementation is part of the final behavior.
