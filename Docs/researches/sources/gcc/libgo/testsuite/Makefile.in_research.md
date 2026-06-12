# Research: sources/gcc/libgo/testsuite/Makefile.in

## Purpose
This is the generated Automake makefile template for the libgo testsuite. It expands `Makefile.am` into a configure-substituted build/test driver with the full Automake/DejaGnu machinery and many configure-time variables.

## Important APIs/data structures
- Standard Automake recursive targets, configure substitutions, and verbosity helpers.
- Testsuite-specific variables inherited from `Makefile.am`: `EXPECT`, `RUNTEST`, `EXTRA_DEJAGNU_SITE_CONFIG`, `AM_RUNTESTFLAGS`, `CLEANFILES`.
- Generated configuration values such as `GOARCH`, `GOOS`, `GOFLAGS`, `glibgo_toolexecdir`, and `glibgo_toolexeclibdir`.

## Control flow
At make time this file drives recursive targets, configuration regeneration dependencies, DejaGnu test execution, and cleanup. The libgo-specific behavior remains the same as `Makefile.am`, but here it is embedded in a much larger generated scaffold that also handles portability wrappers, verbosity modes, and configure substitutions.

## Dependencies
- Output of `automake 1.15.1` and `configure`.
- Top-level GCC config fragments referenced in `am__aclocal_m4_deps`.
- The DejaGnu site configuration and test driver scripts.

## Integration points
- Consumed directly by `make check` in configured build trees.
- Reflects how configure results flow into the testsuite, including Go OS/arch variables and install-path decisions.

## Risks
- As a generated file, manual edits are brittle and will be overwritten.
- Large substitution surface means configure drift can alter testsuite behavior without any source-level change in `Makefile.am`.

## Test/build signals
- Header identifies it as generated from `Makefile.am` by Automake 1.15.1.
- The long configure-variable list is itself a signal that testsuite behavior is highly parameterized by the build configuration.
