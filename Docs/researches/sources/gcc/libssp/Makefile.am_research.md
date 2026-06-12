# Research: sources/gcc/libssp/Makefile.am

## Purpose
`sources/gcc/libssp/Makefile.am` is the maintainer-authored Automake description for GCC's `libssp` subtree. It defines how the stack-smashing protection runtime libraries and public `ssp/*` headers are built, versioned, installed into GCC's target-specific layout, and delegated through GCC's multilib machinery before Automake expands the file into `Makefile.in`.

## Important APIs/data structures
- Automake control variables drive the subtree: `AUTOMAKE_OPTIONS = foreign`, `ACLOCAL_AMFLAGS`, `MAINT_CHARSET`, `AM_CFLAGS`, and `toolexeclib_LTLIBRARIES`.
- Build products are modeled as two libtool libraries: `libssp.la` for the shared/runtime wrapper implementations and `libssp_nonshared.la` for the static nonshared helper built from `ssp-local.c`.
- The source inventory for `libssp.la` is the core data set in the file: `ssp.c` plus the `*-chk.c` fortified wrapper sources such as `memcpy-chk.c`, `snprintf-chk.c`, and `vsprintf-chk.c`.
- Installation layout is encoded through `target_noncanonical`, the computed `gcc_version`, `libsubincludedir`, and `nobase_libsubinclude_HEADERS`, which place `ssp/ssp.h`, `ssp/string.h`, `ssp/stdio.h`, and `ssp/unistd.h` under GCC's versioned include directory.
- Symbol-version handling is represented by the `LIBSSP_USE_SYMVER`, `LIBSSP_USE_SYMVER_GNU`, and `LIBSSP_USE_SYMVER_SUN` conditionals, with `version_arg` and `version_dep` acting as the small state bundle that later feeds link rules.
- `AM_MAKEFLAGS` is a large exported variable set used as a compatibility structure for recursive multi-lib invocations.

## Control flow
- The file starts by deriving `gcc_version` from `@get_gcc_base_ver@` and `../gcc/BASE-VER`, which lets later installation paths embed the exact GCC version.
- It then branches on `LIBSSP_USE_SYMVER`. GNU-style symbol versioning adds `-Wl,--version-script=$(srcdir)/ssp.map`; Sun-style versioning synthesizes `ssp.map-sun` by running `make_sunver.pl` over `ssp.map` and the library object list; otherwise both `version_arg` and `version_dep` are empty.
- Common compile flags are assembled through `AM_CFLAGS = -Wall` plus `$(XCFLAGS)`, while `libssp_nonshared_la_CFLAGS` overrides its target with `-prefer-pic`.
- The primary library target is described by `libssp_la_SOURCES`, empty `libssp_la_LIBADD`, dependency tracking via `libssp_la_DEPENDENCIES`, and link flags that splice together `libtool-version`, any symbol-version argument, host linker flags, and the Darwin `@rpath` workaround when enabled.
- The secondary target `libssp_nonshared.la` is configured as a static library from `ssp-local.c` with `-static` in `libssp_nonshared_la_LDFLAGS`.
- The large `AM_MAKEFLAGS` block intentionally forwards toolchain and install variables into recursive `make` calls. The comment identifies this as a workaround for GNU make handling of `MAKEFLAGS` when called from the GCC toplevel build.
- The file ends by including `../multilib.am`, which is the handoff point from this local build description into GCC's multilib expansion logic.

## Dependencies
- Depends on Automake conditionals and substitutions produced by configuration, especially `LIBSSP_USE_SYMVER*`, `ENABLE_DARWIN_AT_RPATH`, `lt_host_flags`, `target_noncanonical`, `XCFLAGS`, and `get_gcc_base_ver`.
- Consumes local source files and metadata named directly in the file: the `*-chk.c` sources, `ssp-local.c`, public `ssp/*.h` headers, `ssp.map`, and `libtool-version`.
- The Sun symbol-version path explicitly depends on `$(top_srcdir)/../contrib/make_sunver.pl`.
- The recursive build/export path depends on the GCC toplevel variable environment, because `AM_MAKEFLAGS` forwards compiler, archiver, linker, install, and multilib-related settings.
- The final `include $(top_srcdir)/../multilib.am` makes the file dependent on GCC's shared multilib rules rather than being a standalone Automake subtree.

## Integration points
- This is the authoritative source from which `sources/gcc/libssp/Makefile.in` is generated.
- The library install location `$(toolexeclibdir)` integrates `libssp` into GCC's target tool-exec library hierarchy rather than a generic system library directory.
- `libsubincludedir = $(libdir)/gcc/$(target_noncanonical)/$(gcc_version)/include` integrates the exported `ssp` headers with GCC's private target include tree so fortified headers are found alongside the compiler runtime.
- Symbol-version settings integrate this subtree with platform linker conventions, especially GNU ld version scripts and the Sun linker map format.
- The multilib include at the bottom integrates every major build, clean, and install action with GCC's per-multilib recursion model.

## Risks
- `Makefile.am` is the maintenance point, so stale or inconsistent edits here will propagate into regenerated `Makefile.in` and may not be obvious until maintainer regeneration.
- The symbol-version branch is platform-sensitive. A mismatch between linker capabilities and the selected `LIBSSP_USE_SYMVER*` conditional can cause link failures or incorrectly versioned exports.
- The Sun map generation rule depends on the full object list and `LIBADD`; unexpected object changes could invalidate generated symbol maps in ways that are easy to miss.
- The `AM_MAKEFLAGS` workaround is intentionally broad and duplicates some variables. That keeps recursive builds stable, but it also raises the chance of subtle environment coupling with the GCC toplevel build.
- Installing headers under a GCC-versioned private include tree means path computation errors would surface as compiler integration failures rather than obvious local build errors.

## Test/build signals
- `-Wall` in `AM_CFLAGS` signals that the subtree expects warning-clean builds under the configured compiler.
- The use of libtool version metadata from `libtool-version` is the main ABI/versioning signal for produced libraries.
- `libssp_la_DEPENDENCIES = $(version_dep) $(libssp_la_LIBADD)` is a concrete build signal that symbol map generation must complete before link when symbol versioning is enabled.
- The explicit Darwin `@loader_path` handling indicates the maintainers expect runtime-loader validation on that platform rather than assuming generic ELF semantics.
- Inclusion of `../multilib.am` is the strongest build-system signal that success is not just a single local library build; the subtree is expected to participate in GCC's multilib matrix for `all`, `install`, and clean targets.
