# Research: sources/gcc/libquadmath/Makefile.in

## Purpose
This is the generated, configure-expanded build script for libquadmath. It turns the higher-level `Makefile.am` description into concrete compile, link, install, documentation, and multilib recursion rules that a configured GCC build tree can execute directly.

## Important APIs/data structures
- The `@BUILD_LIBQUADMATH_TRUE@`/`FALSE@` substitutions concretize whether quadmath targets exist in the current configuration.
- `am_libquadmath_la_OBJECTS` is the expanded object inventory derived from the full `libquadmath_la_SOURCES` manifest.
- `libquadmath_la_LINK`, `LTCOMPILE`, and `COMPILE` are the concrete libtool/compiler pipelines used for build execution.
- `libquadmath_la_LDFLAGS`, `libquadmath_la_DEPENDENCIES`, `nodist_libsubinclude_HEADERS`, and `libsubincludedir` mirror the library packaging contract from `Makefile.am`.
- `INFO_DEPS`, `DVIS`, `PDFS`, `HTMLS`, `MAKEINFOFLAGS`, and `libquadmath-vers.texi` describe the documentation side of the directory.
- The recursive multilib targets `all-multi`, `install-multi`, `clean-multi`, and friends are fully materialized here.

## Control flow
- Configure and Automake substitution happen before runtime, leaving a file whose conditionals are expressed as commented/uncommented assignments.
- Standard Automake rules compile each source into `.lo` objects and link `libquadmath.la` through libtool.
- If Sun symbol versioning is enabled, the explicit `quadmath.map-sun` rule generates a linker map using `make_sunver.pl`.
- `stamp-build-info` and `stamp-geninsrc` manage Texinfo output.
- `all-local` first ensures documentation prerequisites, then later `all-local: all-multi` extends the default build into multilib recursion.
- `install-exec-local: install-multi` makes installation recurse through multilib variants as part of normal install flow.

## Dependencies
- Generated from `Makefile.am`, `configure`, `aclocal.m4`, `acinclude.m4`, and the listed `../config/*.m4` and libtool macros.
- Uses libtool, the configured C compiler, `makeinfo`, Perl, standard shell utilities, and the top-level multilib machinery.
- Depends on configure substitutions such as `lt_host_flags`, `XCFLAGS`, `REPORT_BUGS_TEXI`, `get_gcc_base_ver`, and tool paths.

## Integration points
- This is the actual make entry point for libquadmath in configured builds, so external orchestration talks to this file rather than `Makefile.am`.
- Ties together library installation, documentation generation, and multilib recursion under one concrete target graph.
- Installs headers into GCC versioned include locations and the library into `$(toolexeclibdir)`, matching compiler-runtime expectations.

## Risks
- As generated output, it should not be edited directly; changes belong in `Makefile.am` or configure macros.
- The file contains two `all-local` definitions by design: one for documentation prerequisites and one for multilib recursion. That layering is valid in make, but easy to misread during debugging.
- The expanded object list and variable surface are large, so subtle configure differences can materially change the build without obvious diffs in the high-level source.
- Multilib recursion relies on explicit `$(MAKE)` visibility for GNU make jobserver behavior; breaking that convention can degrade or deadlock parallel builds.

## Test/build signals
- A successful configured build should produce `libquadmath.la`, header installs, and optionally `libquadmath.info`.
- `quadmath.map-sun`, `stamp-build-info`, and `stamp-geninsrc` are targeted signals for the optional symbol-versioning and documentation paths.
- `clean-local`, `distclean-local`, and `maintainer-clean-local` mirror multilib-aware cleanup expectations.
- The `.NOEXPORT` stanza signals historical scaling concerns in large make environments, similar to other GCC runtime makefiles.
