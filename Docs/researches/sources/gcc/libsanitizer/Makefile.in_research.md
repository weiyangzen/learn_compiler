# Research: sources/gcc/libsanitizer/Makefile.in

## Purpose
Generated Automake makefile template for the `libsanitizer` top level, encoding configure substitutions, recursive targets, install rules, and multilib glue.

## Important APIs/data structures
- Configure substitutions such as `@SANITIZER_SUPPORTED_TRUE@`, `@DEFS@`, `@get_gcc_base_ver@`, `@target_alias@`.
- Generated append variables:
  - `am__append_1` through `am__append_5`
- Core build variables:
  - `SUBDIRS`
  - `DIST_SUBDIRS`
  - `CONFIG_CLEAN_FILES = libsanitizer.spec`
  - `HEADERS`
  - `AM_MAKEFLAGS`
- Regeneration dependencies:
  - `am__aclocal_m4_deps`
  - `am__configure_deps`

## Control flow
- Materializes `Makefile.am` conditionals into `@...@`-guarded append fragments.
- Provides standard Automake recursive targets (`all-recursive`, `install-recursive`, `distclean-recursive`, etc.) that iterate through `SUBDIRS` or `DIST_SUBDIRS`.
- Defines regeneration rules for:
  - `Makefile.in` from `Makefile.am` plus macro dependencies,
  - `configure` from `aclocal.m4` inputs,
  - `config.h.in` from `autoheader`,
  - `libsanitizer.spec` from `config.status`.
- Implements installation/uninstallation of sanitizer public headers and generated `libsanitizer.spec`.
- Appends multilib pseudo-targets (`all-multi`, `install-multi`, `clean-multi`, etc.) and wires them into local targets.

## Dependencies
- Generated from `Makefile.am`, `aclocal.m4`, `configure.ac`, and `../multilib.am`.
- Requires Autoconf/Automake helper files such as `install-sh`, `missing`, `mkinstalldirs`.

## Integration points
- Consumed by `configure`/`config.status` to produce the concrete build-directory `Makefile`.
- Sits between the source `Makefile.am` and the actual recursive build of sanitizer runtime libraries.
- Tracks `acinclude.m4` and many GCC-shared `config/*.m4` files in `am__aclocal_m4_deps`, making it a useful map of build-system provenance.

## Risks
- Because it is generated, manual edits are disposable; maintenance must happen in `Makefile.am` or the macro sources.
- Recursive-build failures can arise from configure substitutions rather than visible source content here, which makes debugging opaque.
- The generated dependency list is long and easy to invalidate if build-system files move.

## Test/build signals
- `make all`, `make install`, and `make distclean` exercising recursive and multilib targets are the relevant signals.
- Re-running automake/autoconf should reproduce this file without semantic drift.
