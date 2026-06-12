# Research: sources/gperf/lib/configure.ac

## Purpose
This file is the autoconf input for the `lib` subdirectory. It sets up the private support library build, wires in gnulib initialization, and prepares `config.h` and `Makefile` generation for the archive that the `src` directory links against.

## Important APIs/Data Structures
Key macros are `AC_PREREQ([2.70])`, `AC_INIT([gperf], [package])`, `AC_CONFIG_SRCDIR([hash.cc])`, `AC_CONFIG_MACRO_DIRS([gnulib-m4])`, `gl_INIT_PACKAGE_VERSION`, `AM_INIT_AUTOMAKE`, `AC_CONFIG_HEADERS([config.h])`, `AC_PROG_CC`, `AC_PROG_CXX`, `gl_EARLY`, `AC_CHECK_TOOL([AR], [ar])`, `AC_PROG_RANLIB`, `gl_INIT`, and `AC_CONFIG_FILES([Makefile])`.
`VERSION_NUMBER` is extracted from `../src/version.cc` with `sed`, then fed into `gl_INIT_PACKAGE_VERSION`.

## Control Flow
Configure generation starts by validating tool versions and source anchors, computes the package version from `version.cc`, initializes automake, enables generated `config.h`, discovers the C/C++ toolchain, initializes gnulib in two phases (`gl_EARLY` and `gl_INIT`), and finally emits `Makefile` and `config.h`.

## Dependencies
It depends on autoconf 2.70+, automake, gnulib macro files under `gnulib-m4`, `hash.cc` as a source-tree anchor, and `../src/version.cc` for version extraction.

## Integration Points
`autogen.sh` populates gnulib files referenced here.
The generated `lib/config.h` is later included from `src/configure.ac` via `AH_BOTTOM`, so this configure script effectively defines the shared configuration base for the `src` directory.

## Risks
The version extraction is text-fragile and couples `lib` configuration to the exact format of a file in a sibling directory.
Gnulib initialization is a large indirect dependency surface; failures may arise from imported macros rather than local build logic.
The higher `AC_PREREQ` than the top-level configure adds another bootstrap compatibility constraint.

## Test/Build Signals
Successful generation of `config.h` and `Makefile`, plus successful detection of `CC`, `CXX`, `AR`, and `RANLIB`, are explicit build signals.
A working gnulib initialization path is the distinguishing integration signal for this directory.
