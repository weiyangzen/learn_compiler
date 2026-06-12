# Research: sources/gcc/libquadmath/Makefile.am

## Purpose
This Automake source defines how `libquadmath` is built, versioned, installed, documented, and propagated across GCC multilib variants. It is the authoritative human-maintained description behind the generated `libquadmath/Makefile.in`.

## Important APIs/data structures
- `if BUILD_LIBQUADMATH` gates almost the entire library build, allowing the directory to exist even when quadmath is unavailable.
- `gcc_version := $(shell @get_gcc_base_ver@ ...)` computes the GCC version directory used for header installation.
- Symbol-versioning knobs:
  - `version_arg` / `version_dep` select either GNU linker version scripts or a generated Sun map file.
  - `quadmath.map-sun` is produced by `make_sunver.pl` from `quadmath.map` plus object/libadd inventories.
- `toolexeclib_LTLIBRARIES = libquadmath.la` defines the installed library.
- `libquadmath_la_LDFLAGS` pulls version-info from `libtool-version`, applies symbol-versioning arguments, host flags, `$(LIBM)`, and optional Darwin loader-path rpath handling.
- `nodist_libsubinclude_HEADERS = quadmath.h quadmath_weak.h` and `libsubincludedir = $(libdir)/gcc/$(target_alias)/$(gcc_version)/include` define the header installation contract.
- `libquadmath_la_SOURCES` is the full source manifest spanning math functions, printf support, and `strtod` conversion code.
- `AM_MAKEFLAGS` and `FLAGS_TO_PASS` explicitly forward a large set of build variables to recursive multilib invocations.
- `STAMP_GENINSRC` and `STAMP_BUILD_INFO` drive documentation generation/copying based on conditionals.

## Control flow
- If quadmath is enabled, the makefile defines the library target, header install target, source manifest, and optional symbol-versioning recipe.
- `stamp-build-info` runs `makeinfo` to produce `libquadmath.info` from Texinfo sources.
- `stamp-geninsrc` copies the built `libquadmath.info` back into the source tree when generated-files-in-srcdir mode is enabled.
- `all-local` depends on the active stamp targets, ensuring docs are refreshed as part of a normal build.
- `libquadmath-vers.texi` is synthesized with the configured bug-report URL.
- `include ../multilib.am` pulls in recursive multilib rules; later `all-multi`, `install-multi`, and related targets fan the build out across multilib variants.

## Dependencies
- Automake, libtool, Texinfo `makeinfo`, Perl for the Sun version-script conversion path, and the GCC top-level `multilib.am`.
- Configure conditionals such as `BUILD_LIBQUADMATH`, `LIBQUAD_USE_SYMVER_*`, `GENINSRC`, `BUILD_INFO`, and `ENABLE_DARWIN_AT_RPATH`.
- Library link dependency `$(LIBM)` and host flags `$(lt_host_flags)`.

## Integration points
- Installs headers into GCC's internal include hierarchy rather than a generic system include directory.
- Integrates with platform-specific linker behavior through GNU/Sun versioning and Darwin rpath handling.
- Participates in GCC multilib orchestration via `FLAGS_TO_PASS` and `../multilib.am`.
- Produces user-facing documentation artifacts (`libquadmath.info`) in addition to the library itself.

## Risks
- The large explicit source list must stay aligned with the real source tree; omissions or stale entries change library surface area silently.
- Symbol-versioning support is platform-conditional and split across GNU and Sun implementations, which increases drift risk.
- Documentation generation is mixed into normal build/local targets; missing Texinfo tooling or stale generated info files can affect otherwise successful library builds.
- The heavy manual forwarding in `AM_MAKEFLAGS` exists specifically to work around GNU make behavior, so later simplification attempts could reintroduce hard-to-debug multilib failures.

## Test/build signals
- Main build outputs are `libquadmath.la`, installed headers, and optionally `libquadmath.info`.
- Successful creation of `quadmath.map-sun` is a specific signal for the Sun symbol-versioning path.
- `all-local`, `install-exec-local`, and the multilib `*-multi` targets show that both single-config and multilib builds are expected execution paths.
- `CLEANFILES` and `MAINTAINERCLEANFILES` show the expected transient documentation artifacts.
