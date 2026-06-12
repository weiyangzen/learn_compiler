# Research: sources/gperf/tests/configure.ac

## Purpose

This Autoconf input bootstraps the local test directory for gperf. It discovers the C and C++ toolchains and decides whether the optional syntax-validation matrix should be enabled.

## Important APIs/data structures

The file exposes the standard Autoconf macros `AC_INIT`, `AC_CONFIG_SRCDIR`, `AC_CONFIG_AUX_DIR`, `AC_PROG_CC`, `AC_PROG_CPP`, `AC_PROG_CXX`, `AC_PROG_CXXCPP`, `AC_SUBST([CHECK_LANG_SYNTAX])`, and `AC_CONFIG_FILES([Makefile])`.

## Control flow

Configure checks compilers, then conditionally sets `CHECK_LANG_SYNTAX` to `check-lang-syntax` only when both the C and C++ compilers are GNU. That substituted variable later determines whether `extracheck` in `Makefile.in` actually runs anything.

## Dependencies

Dependencies are Autoconf itself, the test directory layout, and the existence of `c-parse.gperf` as the source-directory anchor.

## Integration points

Its direct integration point is generation of `Makefile` from `Makefile.in`, especially the `@CHECK_LANG_SYNTAX@` substitution used in the optional test path.

## Risks

The gating logic is narrow by design: non-GNU compilers skip the syntax matrix even if they might work. That reduces false failures but also lowers coverage on other toolchains.

## Test/build signals

Success means `configure` can emit a usable `Makefile`. The visible downstream effect is whether `extracheck` expands into `check-lang-syntax` or an empty no-op.
