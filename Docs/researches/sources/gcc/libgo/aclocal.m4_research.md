# Research: sources/gcc/libgo/aclocal.m4

## Purpose

This file is the generated macro bundle that feeds `autoconf` for the `libgo` subtree. It collects Automake, Libtool, and GCC-shared M4 macros so `configure.ac` can expand into a `configure` script that knows how to detect compilers, dependency tracking behavior, auxiliary tools, tar formats, install behavior, and multilib-related conditionals used later by `Makefile.in`.

## Important APIs/data structures

- The file's API surface is its M4 macro definitions, especially `AM_AUTOMAKE_VERSION`, `AM_SET_CURRENT_AUTOMAKE_VERSION`, `AM_PROG_AS`, `AM_CONDITIONAL`, `_AM_DEPENDENCIES`, `AM_DEP_TRACK`, `AM_OUTPUT_DEPENDENCY_COMMANDS`, `AM_MAKE_INCLUDE`, `AM_MISSING_PROG`, `_AM_PROG_CC_C_O`, `AM_SANITY_CHECK`, `AM_SILENT_RULES`, `AM_PROG_INSTALL_STRIP`, and `_AM_PROG_TAR`.
- Macro state is carried through Autoconf cache variables and substitutions such as `am_cv_$1_dependencies_compiler_type`, `DEPDIR`, `AMDEPBACKSLASH`, `AMDEP`, `am__include`, `am__quote`, `AM_V`, `AM_DEFAULT_V`, `INSTALL_STRIP_PROGRAM`, `am__tar`, and `am__untar`.
- `AM_CONDITIONAL` establishes the `FOO_TRUE`/`FOO_FALSE` substitution pair pattern that `Makefile.in` later uses for conditionally enabled fragments.
- The end-of-file `m4_include(...)` statements are a key dependency table, importing additional GCC-specific macros from `../config/*.m4` and Libtool support files from `config/*.m4`.

## Control flow

At `autoconf` time, `aclocal.m4` is not executed as a shell script; instead, `configure.ac` expands through these macros. The early macros pin the Autoconf/Automake version expectations and warn when regeneration uses a mismatched toolchain version.

The next major branch defines build-environment probes. `AM_PROG_AS` sets assembler defaults from the C compiler. `_AM_DEPENDENCIES`, `AM_SET_DEPDIR`, `AM_DEP_TRACK`, `AM_OUTPUT_DEPENDENCY_COMMANDS`, and `AM_MAKE_INCLUDE` collectively determine whether the active compiler and `make` implementation support dependency file generation and how those files should be included in generated makefiles.

Several helper macros then normalize tool usage around portability constraints. `AM_AUX_DIR_EXPAND` canonicalizes the auxiliary-tool directory; `AM_MISSING_HAS_RUN` and `AM_MISSING_PROG` wrap optional maintainer tools through `missing`; `_AM_PROG_CC_C_O` checks whether the compiler accepts `-c -o` together and falls back to the `compile` helper if not; `AM_SANITY_CHECK` rejects unsafe source/build directories and broken file timestamps; and `AM_SILENT_RULES` negotiates verbosity support with the detected `make`.

Packaging and installation support is handled by `AM_PROG_INSTALL_STRIP` and `_AM_PROG_TAR`, which configure cross-safe stripping and discover a workable tar implementation/format. Finally, the `m4_include` lines pull in libgo/GCC-specific macro sources such as multilib, hwcaps, toolexeclibdir, and unwind handling so `configure.ac` can emit the substitution variables and conditionals consumed by `Makefile.in`.

## Dependencies

- GNU Autoconf 2.69 semantics and Automake 1.15.1 macro conventions, as called out in the header/version guards.
- M4 include files from sibling GCC directories: `../config/depstand.m4`, `hwcaps.m4`, `lead-dot.m4`, `multi.m4`, `override.m4`, `toolexeclibdir.m4`, `unwind_ipinfo.m4`, plus Libtool macro files under `config/`.
- Autoconf auxiliary helper scripts referenced by macros, including `depcomp`, `missing`, and `compile`.
- External host tools probed indirectly by generated `configure` logic: `make`, compiler drivers, `tar`, `cpio`, `pax`, `strip`, `sed`, `grep`, `ls`, `pwd`, and shell builtins.

## Integration points

- `configure.ac` depends on this file as its macro library; regenerating `configure` requires `aclocal.m4` plus the included M4 fragments to stay in sync.
- `Makefile.in` explicitly lists `aclocal.m4` and its included macro files in `am__aclocal_m4_deps`, so macro changes trigger build-system regeneration in maintainer mode.
- Automake conditionals and substitutions emitted via these macros become the `@...@`, `FOO_TRUE`, and `FOO_FALSE` expansions that gate `libgo` targets, install paths, verbosity, and dependency tracking.
- GCC-shared M4 fragments included here connect `libgo` to the larger GCC build system rather than treating it as a standalone Go library project.

## Risks

- This is generated output; manual edits are high-risk because `aclocal` will overwrite them.
- Version skew matters: the header explicitly warns that using a different Autoconf version may work but is not guaranteed, so maintainer regenerations can introduce subtle build-system drift.
- Dependency-tracking and include-style detection rely on trial compilations and temporary files. On unusual compilers or `make` variants, false negatives can silently degrade incremental-build behavior.
- Absolute-path expansion in `AM_AUX_DIR_EXPAND` improves robustness in subdirectories but reduces relocatability of configured trees without rerunning `configure`.

## Test/build signals

- A healthy regeneration path is: `aclocal.m4` plus included M4 files feed `autoconf`, which produces `configure`, which then emits `Makefile`/`config.status` with matching dependency-tracking and conditional logic.
- Warnings about mismatched Autoconf versions, missing or too-old `missing` scripts, failed `-c -o` compiler tests, or inability to detect `make` include syntax are all concrete build-system health signals.
- Successful dependency bootstrap is indicated when generated makefiles can create or include dummy depfiles instead of failing early on missing `.P`/`.Po` files.
- Successful `AM_SANITY_CHECK` behavior depends on sane timestamps and safe directory names; failures there signal environment issues before libgo compilation even starts.
