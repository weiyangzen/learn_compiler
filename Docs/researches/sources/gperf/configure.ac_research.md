# Research: sources/gperf/configure.ac

## Purpose
This is the top-level autoconf input for gperf. Its job is intentionally small: declare the package bootstrap requirements, locate the source tree root, generate the top-level `Makefile`, and recurse into the project subdirectories.

## Important APIs/Data Structures
The defining macros are `AC_PREREQ([2.64])`, `AC_INIT`, `AC_CONFIG_SRCDIR([doc/gperf.texi])`, `AC_CONFIG_AUX_DIR([build-aux])`, `AC_CONFIG_FILES([Makefile])`, and `AC_CONFIG_SUBDIRS([lib src tests doc])`.
A custom `extrasub` sed fragment rewrites every `@subdir@` placeholder into four emitted lines, one for each configured subdirectory.

## Control Flow
Autoconf processes the standard initialization macros, records the top-level source anchor, arranges to generate `Makefile`, registers the recursive configure subdirectories, installs the `extrasub` sed transform, and emits outputs with `AC_OUTPUT`.

## Dependencies
The file depends on autoconf 2.64+, the presence of `doc/gperf.texi` as a source-tree sanity check, and a `build-aux` directory for helper scripts.

## Integration Points
`Makefile.in` depends on the custom `@subdir@` placeholder expansion defined here.
The top-level configure script generated from this file delegates real feature detection and compiler checks to `lib/configure.ac`, `src/configure.ac`, `tests/configure.ac`, and `doc/configure.ac`.

## Risks
The top-level configuration is minimal but customized. The sed-based `extrasub` substitution is nonstandard and easy to break if `Makefile.in` changes shape.
Because almost all logic is pushed into sub-configures, failures can appear far from the top-level source that initiated them.

## Test/Build Signals
Successful generation of `Makefile` and successful recursive configure execution in `lib`, `src`, `tests`, and `doc` are the main signals.
The explicit `AC_CONFIG_SRCDIR` anchor provides a guard against running configure from the wrong directory.
