# Research: sources/gperf/src/configure.ac

## Purpose
This is the autoconf input for the `src` directory, where the actual `gperf` executable is built. It handles compiler discovery, one feature probe for stack-based variable-length arrays in C++, optional math-library linkage, and inclusion of `lib/config.h` into the generated local configuration header.

## Important APIs/Data Structures
Key macros include `AC_CONFIG_SRCDIR([main.cc])`, `AC_CONFIG_HEADERS([config.h])`, the standard compiler/program probes (`AC_PROG_CC`, `AC_PROG_CPP`, `AC_PROG_CXX`, `AC_PROG_CXXCPP`, `AC_PROG_INSTALL`), a cached compile test stored in `gp_cv_cxx_dynamic_array`, `AC_CHECK_LIB([m], [rand], ...)`, and an `AH_BOTTOM` block that includes `"../lib/config.h"`.
The configure substitution `GPERF_LIBM` is exported for link-time use in `src/Makefile.in`.

## Control Flow
The script initializes configure state, discovers the C/C++ toolchain, runs a compile test for stack-allocated variable-size arrays under C++, conditionally defines `HAVE_DYNAMIC_ARRAY`, probes whether `rand` requires linking with `-lm`, appends the shared `lib/config.h` include to the generated local header, and emits `Makefile` plus `config.h`.

## Dependencies
It depends on autoconf, the `main.cc` source anchor, the sibling `../build-aux` directory, and the `lib` configure step having produced `../lib/config.h`.

## Integration Points
`src/Makefile.in` consumes `@GPERF_LIBM@` and the generated `config.h`.
The `AH_BOTTOM` include makes `src/config.h` a thin wrapper over `lib/config.h`, so the source directory inherits gnulib and package configuration from the support library configure stage.

## Risks
The VLA probe changes generated code paths based on compiler support, so behavior can vary across toolchains even with the same source.
The coupling to `../lib/config.h` means `src` is not independently configurable.
Math-library detection is narrow; it tests `rand`, not project-specific numeric routines.

## Test/Build Signals
Successful compiler discovery and `config.h` generation are baseline signals.
The `HAVE_DYNAMIC_ARRAY` probe and `GPERF_LIBM` substitution are the two notable feature-detection outputs that downstream compilation can inspect.
