# Research: sources/libtool/configure.ac

## Purpose
This is the top-level Autoconf input for GNU Libtool. It declares the package identity, bootstrap/build prerequisites, libltdl integration, gnulib setup, compiler/language probes, test infrastructure, and generated output files.

## Important APIs/data structures
- Core Autoconf macros: `AC_INIT`, `AC_CONFIG_HEADERS`, `AC_CONFIG_SRCDIR`, `AC_CONFIG_AUX_DIR`, `AC_CONFIG_MACRO_DIRS`, `AC_CONFIG_FILES`, `AC_OUTPUT`.
- Automake/Gnulib/Libtool macros: `AM_INIT_AUTOMAKE`, `GL_EARLY`, `GL_INIT`, `LT_INIT`, `_LTDL_SETUP`, `LT_LANG(...)`.
- Local macro redefinitions wrap `AC_CONFIG_AUX_DIR`, `LT_CONFIG_LTDL_DIR`, and `AC_CONFIG_MACRO_DIRS` to also `AC_SUBST` their chosen directories for makefiles.
- Substituted outputs include `package_revision`, `AUTOM4TE`, `AUTOTEST`, `pkgaux_scripts`, `to_host_file_cmd`, `to_tool_file_cmd`, and `with_aix_soname`.

## Control flow
Autoconf processes this file in stages. It first establishes package metadata, compatibility shims for older Autoconf, and directory choices for aux files, macros, and libltdl. It then configures Autotest helpers, emits a version banner, probes required shell/build tools, initializes Automake and Autobuild, and sets libtool-specific install variables. Compiler and preprocessor probes run before `LT_INIT`, after which the file enables many language front ends and exports path-conversion helpers for the test suite. Gnulib initialization, documentation tool discovery, and final `Makefile` generation finish the configure pipeline.

## Dependencies
- Autoconf at least 2.64 and Automake at least 1.11.1 for bootstrap.
- `build-aux/git-version-gen` to synthesize the package version and revision.
- Libtool, gnulib, autobuild, and test infrastructure macros must be available in the configured macro path.
- C compiler and preprocessor; optional support for several additional language toolchains.

## Integration points
- `bootstrap` parses this file to discover aux/macro directories, package metadata, gettext/libtool usage, and minimum tool versions.
- Generated `configure` and `Makefile`s drive the entire build/test flow.
- `libltdl` is embedded via `LT_CONFIG_LTDL_DIR([libltdl], [nonrecursive])`.

## Risks
- Version derivation depends on `git-version-gen` and `.tarball-version`; failures there can break `AC_INIT`.
- The file carries compatibility shims for older Autoconf, which increase complexity and maintenance burden.
- Broad language enablement expands the surface area for platform/compiler regressions in the test suite.

## Test/build signals
- `AC_CONFIG_TESTDIR([tests])` and exported `AUTOTEST` show explicit test-suite integration.
- Configure-time failures in compiler, gnulib, libtool, or helper-tool probes prevent build generation.
- Final outputs are `Makefile` and `gnulib-tests/Makefile`, making successful `configure` generation a key build signal.
