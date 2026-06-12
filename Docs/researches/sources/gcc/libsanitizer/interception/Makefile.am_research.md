# Research: sources/gcc/libsanitizer/interception/Makefile.am

## Purpose
This Automake source file defines how the `interception` support library is compiled inside libsanitizer. Its job is to build a non-installed convenience library containing the platform interception backends and a type-compatibility test translation unit.

## Important APIs/data structures
- `noinst_LTLIBRARIES = libinterception.la` marks the library as an internal build artifact.
- `interception_files` lists `interception_linux.cpp`, `interception_mac.cpp`, `interception_win.cpp`, and `interception_type_test.cpp`.
- `AM_CPPFLAGS` and `AM_CXXFLAGS` establish include roots, GNU++17, PIC, hidden visibility, and sanitizer-friendly compilation flags like `-fno-builtin`, `-fno-exceptions`, and `-fno-rtti`.
- `AM_MAKEFLAGS` forwards top-level variables to work around GNU make behavior in the GCC superproject build.

## Control flow
Build flow is simple: collect the listed source set, compile each file as a libtool object, and link them into `libinterception.la`. Configuration variables are inherited from the surrounding top-level GCC/libsanitizer build.

## Dependencies
The build depends on the local `include` tree, the libsanitizer top source directory, libtool, Automake, and the raw libstdc++ C++ flags propagated through `LIBSTDCXX_RAW_CXX_CXXFLAGS`.

## Integration points
This library is an internal dependency for sanitizer runtimes that need symbol interception. Its sources map directly to the listed platform-specific interception implementations and to the compile-time type test.

## Risks
The file bakes in aggressive compiler flags and assumes C++17 support. Because it uses internal convenience-library wiring, changes to top-level variable propagation or libtool behavior can break the build in less obvious ways than ordinary leaf libraries.

## Test/build signals
The strongest build signal is the inclusion of `interception_type_test.cpp` in the normal source set, which means type-compatibility checks run during regular compilation. The file also clearly shows this library is built everywhere but not installed as a public artifact.
