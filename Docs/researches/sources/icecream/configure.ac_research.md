# Research: sources/icecream/configure.ac

## Purpose
This is the top-level autotools configuration script for Icecream. It establishes project versioning, compiler and warning policy, optional features, library/header probes, install-path substitutions, and the generated `Makefile` set for all major subdirectories.

## Important APIs/Data Structures
Key autotools macros include `AC_INIT`, `AM_INIT_AUTOMAKE`, `AC_PROG_CC/CXX`, `PKG_CHECK_MODULES`, `AC_CHECK_HEADERS`, `AC_CHECK_FUNCS`, `AC_CHECK_LIB`, and repeated `AC_CONFIG_FILES` calls. Project-specific data includes the `icecream_version_*` m4 definitions, optional feature toggles such as `--enable-debug`, `--enable-clang-wrappers`, `--enable-gcc-show-caret`, and substituted paths like `BINDIR`, `RUNDIR`, and `PKGLIBEXECDIR`.

## Control Flow
The script starts by defining the version and initializing autotools/libtool, then forces a C++11 compile check and applies warning/debug flags based on compiler identity and `--enable-debug`. It proceeds through capability detection for libcap-ng, docs tools, headers, functions, socket libraries, liblzo2, libzstd, libarchive, and compiler feature probes; finally it generates `Makefile`s and configured scripts such as `client/icecc-create-env`, computes install-path macros, substitutes `PKGLIBEXECDIR`, and calls `AC_OUTPUT`.

## Dependencies
Build dependencies declared or probed here include liblzo2, libzstd, libarchive, optional libcap-ng, and a functioning autotools/libtool toolchain. The file also contains platform-sensitive checks for Linux, BSD, macOS, DragonFly, and sanitizer usage.

## Integration Points
Every file in this subset is indirectly shaped by this script through generated macros in `config.h` and install-path substitutions. In particular, `client/util.cpp` and `daemon/load.cpp` rely on configure-defined feature macros, and `client/icecc-create-env.in` plus `compilerwrapper/Makefile.am` rely on configured bindir/libexecdir substitutions.

## Risks
This file centralizes many platform and feature assumptions, so configuration mistakes can silently alter runtime behavior across the client and daemon. It also contains two `AC_OUTPUT` calls, which is unusual in modern autotools flows and worth treating carefully if the configuration script is refactored.

## Test/Build Signals
Its primary signals are configure-time success/failure messages: missing required libraries like `lzo2` are fatal, while missing docs tools only warn. It also directly controls generated test infrastructure by emitting `tests/Makefile`, `unittests/Makefile`, `tests/test-setup.sh`, and configured helper scripts like `client/icecc-create-env`.
