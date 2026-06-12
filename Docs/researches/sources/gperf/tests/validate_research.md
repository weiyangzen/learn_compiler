# Research: sources/gperf/tests/validate

## Purpose

This shell script is the compile-and-run validator used by `check-lang-syntax`. It turns one `.gperf` input and a set of gperf options into generated source, compiler invocations, and execution checks across several language modes.

## Important APIs/data structures

Its external interface is `validate languages input.gperf [more gperf options]`, plus environment variables `GPERF`, `CC`, `CFLAGS`, `CXX`, `CXXFLAGS`, and `CPPFLAGS`. The internal helper `verbose()` echoes and executes commands.

## Control flow

The script splits the comma-separated language list, runs gperf once per language dialect (`KR-C`, `C`, `ANSI-C`, `C++`), compiles the generated `valitest.c` with the matching compiler flags, and executes the result. It exits on the first failure because `set -e` is enabled.

## Dependencies

Dependencies include a working shell, gperf, GCC/G++-like compilers as documented in the header comment, and the inline `main` trailers embedded in the `jstest*.gperf` fixtures.

## Integration points

`Makefile.in` packages this script into the `VALIDATE` variable and uses it as the engine behind the large `check-lang-syntax` matrix.

## Risks

The script assumes old GNU compiler flag conventions such as `-ansi -pedantic` and a generated symbol surface that matches gperf defaults or explicitly renamed options. Portability outside that toolchain profile is limited by design.

## Test/build signals

Success is purely behavioral: every generated `valitest` must compile and exit with status 0 for every requested language mode.
