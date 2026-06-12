# Research: sources/gcc/libiberty/configure.ac

## Purpose
`configure.ac` is the Autoconf source for `libiberty`. Its job is to produce a `configure` script that selects platform-specific build settings, discovers compiler and host capabilities, chooses replacement objects for missing libc functionality, and emits the generated files and substitutions that downstream makefiles consume.

## Important APIs/Data Structures
- Autoconf entry/configuration macros: `AC_INIT`, `AC_CONFIG_SRCDIR`, `AC_CONFIG_AUX_DIR`, `AC_CONFIG_HEADERS`, `AC_CONFIG_FILES`, `AC_OUTPUT`.
- User-facing option parsing: `AC_ARG_WITH` for `target-subdir`, `build-subdir`, `cross-host`, `newlib`; `AC_ARG_ENABLE` for `maintainer-mode`, `multilib`, and `install-libiberty`.
- Tool and compiler discovery: `AC_CHECK_TOOL(AR, ar)`, `AC_CHECK_TOOL(RANLIB, ranlib, :)`, `AC_PROG_CC`, `AC_PROG_INSTALL`, `AC_PROG_CC_C_O`, `AC_PROG_CPP_WERROR`.
- GCC-specific helper macros: `GCC_NO_EXECUTABLES`, `CLANG_PLUGIN_FILE`, `GCC_PLUGIN_OPTION`, `ACX_PROG_CC_WARNING_OPTS`, `ACX_PROG_CC_WARNING_ALMOST_PEDANTIC`, `GCC_PICFLAG`, `GCC_CET_HOST_FLAGS`, `GCC_CHECK_ASSEMBLER_HWCAP`.
- Replacement-object orchestration: `AC_LIBOBJ`, `AC_REPLACE_FUNCS`, `LIBOBJS`, plus shell variables such as `setobjs`, `CHECK`, `frag`, `target_header_dir`, `INSTALL_DEST`, `BUILD_INFO`, and `HAVE_PERL`.

## Control Flow
- The script starts by computing `libiberty_topdir` from `srcdir`, `with_build_subdir`, and `with_target_subdir`, then exports it for later path resolution.
- It evaluates maintainer-only behavior, documentation tooling (`makeinfo`), and optional Perl support before canonicalizing the host and choosing `AR`/`RANLIB`.
- Build mode is then shaped by `multilib`, `install-libiberty`, and cross-compilation context. Shared-library handling is adjusted for build-subdir configurations, and `frag`/`host_makefile_frag` are selected from host patterns.
- Compiler feature probes establish warning flags, `-c -o` support, constants/inline/endianness, large-file support, plugin-capable `ar`/`ranlib`, and PIC/CET/HWCAP related substitutions.
- A long middle section decides how `libiberty` should satisfy missing libc functionality. It uses explicit host/newlib/Mingw/VxWorks/DJGPP branches first, then falls back to generic `AC_REPLACE_FUNCS`, declaration checks, variable checks, and platform-specific overrides.
- The tail selects install destination (`libdir` vs `tooldir`), normalizes `LIBOBJS`, configures `Makefile` and `testsuite/Makefile`, runs multilib command hooks, and finally emits output files.

## Dependencies
- Depends on Autoconf and GCC-specific M4 macro definitions referenced by names like `GCC_NO_EXECUTABLES`, `CLANG_PLUGIN_FILE`, and `libiberty_AC_FUNC_STRNCMP`.
- Assumes the presence of shell tools such as `makeinfo`, `perl`, `ar`, `ranlib`, and a working C compiler where executable tests are permitted.
- Uses generated `config.h` and makefile substitutions as the bridge to C sources such as `copysign.c`, `cp-demangle.c`, `cp-demint.c`, `cplus-dem.c`, and `crc32.c`, all of which conditionally include `config.h`.

## Integration Points
- Emits `config.h:config.in`, which controls `HAVE_CONFIG_H` code paths across the listed C sources.
- Determines `LIBOBJS`, which is how libiberty injects replacement implementations into the final library build.
- Produces `Makefile` and `testsuite/Makefile`, and exports install-path variables such as `target_header_dir` and `INSTALL_DEST`.
- Host and compiler probes directly affect whether demangler code, math compatibility helpers, and utility routines are built with fallback declarations, warning flags, and target-specific options.

## Risks
- The script encodes a large amount of host-specific shell branching. Reordering or simplifying those branches can silently change which fallback objects are selected.
- Cross and multilib modes deliberately avoid some executable-link tests; changes here can break target-library builds that do not have a runnable target.
- Plugin option propagation into `AR`/`RANLIB` is conditional and tool-help based, so it is sensitive to wrapper tools and unexpected output formats.
- Many results are cached or inferred from host triples. Incorrect host matching can produce valid-looking but wrong builds.

## Test/Build Signals
- Positive signals include successful generation of `config.h`, `Makefile`, and `testsuite/Makefile`, plus populated substitutions like `BUILD_INFO`, `CHECK`, `LIBOBJS`, and `INSTALL_DEST`.
- The script explicitly warns when `makeinfo` is missing or too old, which is a build-signal for documentation degradation rather than a full failure.
- `CHECK=really-check` is only set for non-target-library configurations, so that value is a signal that the testsuite is expected to run in the current build mode.
- The SHA1 hardware probe near the end is a compile-time signal: success defines `HAVE_X86_SHA1_HW_SUPPORT`, failure leaves the optimization disabled without aborting the build.
