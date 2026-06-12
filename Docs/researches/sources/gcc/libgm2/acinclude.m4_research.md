# Research: sources/gcc/libgm2/acinclude.m4

## Purpose
Defines libgm2-specific and borrowed `GLIBCXX_*` Autoconf macros that configure host characteristics, delayed conditionals, time/gettimeofday support, locale backend selection, and `__float128` availability.

## Important APIs/data structures
- Conditional macros: `GLIBCXX_CONDITIONAL`, `GLIBCXX_EVALUATE_CONDITIONALS`.
- Host/setup macros: `GLIBCXX_CHECK_HOST`, `GLIBCXX_CONFIGURE`, `GLIBCXX_ENABLE`.
- Feature probes: `GLIBCXX_ENABLE_LIBSTDCXX_TIME`, `GLIBCXX_CHECK_GETTIMEOFDAY`, `GLIBCXX_ENABLE_CLOCALE`, `GLIBCXX_ENABLE_FLOAT128`.
- Key configure outputs include `SUBDIRS`, path substitutions, locale source file substitutions, `USE_NLS`, and conditionals like `ENABLE_FLOAT128`.

## Control flow
- The macros are expanded during `configure` generation/execution, not at program runtime.
- `GLIBCXX_CONFIGURE` normalizes source/build paths, processes top-level `--with-*` options, finds tools, detects libc flavor, and sources `configure.host`.
- `GLIBCXX_ENABLE_LIBSTDCXX_TIME` probes OS families and libraries for `clock_gettime`, `nanosleep`, and `sched_yield`.
- `GLIBCXX_CHECK_GETTIMEOFDAY` compiles/link-tests `gettimeofday`.
- `GLIBCXX_ENABLE_CLOCALE` selects a locale backend model, optionally enables NLS/gettext, and exports a set of backend-specific file substitutions.
- `GLIBCXX_ENABLE_FLOAT128` uses a compile-only C++ test to detect whether `__float128` is distinct from `double` and `long double`.

## Dependencies
- Depends on Autoconf, Automake conditionals, GCC top-level macros, `configure.host`, compiler/link test helpers, and target OS naming conventions.
- Uses many standard m4/autoconf primitives plus GCC-specific helpers such as `GCC_TRY_COMPILE_OR_LINK`.

## Integration points
- Included into `aclocal.m4` generation and ultimately consumed by `configure.ac`/`configure`.
- Influences generated makefiles and preprocessor defines used by libgm2 and borrowed libstdc++-style support code.
- Acts as a pruned adaptation layer from libstdc++ configury to libgm2 needs.

## Risks
- The file is partly borrowed from libstdc++; upstream divergence can create stale assumptions.
- Feature-detection logic is highly platform-sensitive and hard to validate exhaustively.
- Locale and time feature probes directly affect selected source files and macros, so false positives or negatives can break builds in nonobvious ways.

## Test/build signals
- Changes should be validated by regenerating configure artifacts and running configure on representative hosts/targets.
- Cross, newlib, Darwin, GNU libc, and float128-capable builds are especially relevant.
- The header comment explicitly says the file was heavily pruned, which is a maintenance signal that local intent may differ from upstream libstdc++ behavior.
