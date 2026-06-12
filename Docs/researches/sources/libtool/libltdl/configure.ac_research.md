# Research: sources/libtool/libltdl/configure.ac

## Purpose
This Autoconf input defines how a vendored `libltdl` subdirectory should be configured when users import libltdl into another project via `libtoolize --ltdl`.

## Important APIs/data structures
- Autoconf macros: `AC_INIT`, `AC_CONFIG_HEADERS`, `AC_CONFIG_SRCDIR`, `AC_CONFIG_AUX_DIR`, `AC_CONFIG_FILES`, `AC_OUTPUT`.
- Automake and libtool macros: `AM_INIT_AUTOMAKE`, `AM_SILENT_RULES`, `LT_INIT`, `_LTDL_SETUP`.
- `LT_CONFIG_LTDL_DIR([.])` asserts that this configure script describes the libltdl directory itself.
- `pkgdatadir` is set directly to `$datadir/$PACKAGE`.

## Control flow
Autoconf reads this file to initialize a standalone libltdl package configuration. It establishes package metadata and headers, points back to the parent project’s `build-aux` directory, initializes Automake, sets a package data directory, enables libtool with `dlopen` and `win32-dll` support, runs `_LTDL_SETUP`, and emits a single `Makefile`.

## Dependencies
- Autoconf 2.59 or newer.
- Libtool macros for `LT_INIT` and `_LTDL_SETUP`.
- Expected source anchor `ltdl.c` and parent helper directory `../build-aux`.

## Integration points
- Copied into downstream projects by `libtoolize --ltdl`.
- Activated when a consuming project uses `LT_WITH_LTDL` and chooses the bundled libltdl instead of an installed copy.
- Shares helper infrastructure with the parent project through `../build-aux`.

## Risks
- The version string is hard-coded (`2.4.3a` in this file), so divergence from the parent package version must be managed deliberately.
- Relative aux-dir assumptions can break if downstream projects rearrange the vendored subtree.
- As a template-like file for redistribution, accidental local-only edits can propagate widely.

## Test/build signals
- Successful `autoconf` on this file yields a `Makefile` and `config.h`.
- `_LTDL_SETUP` and `LT_INIT` failures surface early if the required loader/platform support macros are unavailable.
