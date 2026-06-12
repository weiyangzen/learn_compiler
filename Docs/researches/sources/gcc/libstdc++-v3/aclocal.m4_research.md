# Research: sources/gcc/libstdc++-v3/aclocal.m4

## Purpose

`aclocal.m4` is the generated macro bundle that libstdc++’s configure machinery imports from Automake and related Autoconf support files. Unlike `acinclude.m4`, it does not encode libstdc++ feature policy; it supplies the generic build-system infrastructure macros that make `configure.ac` and project-local macros executable. It effectively pins this directory to the Automake 1.15.1 / Autoconf 2.69 macro set used when the file was generated.

## Important APIs / Data Structures

- Version and compatibility guards:
  - `AM_AUTOMAKE_VERSION`
  - `_AM_AUTOCONF_VERSION`
  - `AM_SET_CURRENT_AUTOMAKE_VERSION`
  - top-level `m4_if` warning if the running Autoconf version differs from 2.69
- Core Automake macros:
  - `AM_INIT_AUTOMAKE`: initializes package metadata, helper tools, sanity checks, dependency tracking hooks, install helpers, tar format support, and language dependency macros.
  - `AM_CONDITIONAL`: defines `<NAME>_TRUE` / `<NAME>_FALSE` substitutions and validates that the conditional was always expanded.
  - `AM_MAINTAINER_MODE`, `AM_SILENT_RULES`, `AM_SANITY_CHECK`, `AM_MISSING_PROG`, `AM_PROG_INSTALL_STRIP`, `AM_PROG_INSTALL_SH`, `AM_AUX_DIR_EXPAND`
- Internal option plumbing:
  - `_AM_MANGLE_OPTION`, `_AM_SET_OPTION`, `_AM_SET_OPTIONS`, `_AM_IF_OPTION`
  - `_AM_SUBST_NOTMAKE` and `AM_SUBST_NOTMAKE`
- Compiler/dependency helpers:
  - redefinition of `AC_PROG_CC` to append `_AM_PROG_CC_C_O`
  - `_AM_DEPENDENCIES` hooks via `AM_INIT_AUTOMAKE`
  - `_AM_PROG_TAR` for archive-format selection

The dominant data model is M4 macro expansion plus shell substitutions registered for later `configure` output. Unlike ordinary source code, state is carried through macro definitions, required macro ordering, and generated shell variables such as `am__api_version`, `am_aux_dir`, `CYGPATH_W`, `PACKAGE`, and `VERSION`.

## Control Flow

This file is also a macro library rather than a script. Its effective execution path begins when `configure.ac` invokes `AM_INIT_AUTOMAKE`:

- `AM_INIT_AUTOMAKE` requires version-tracking macros, installation helpers, sanity checks, `awk`, `mkdir -p`, dependency tracking support for enabled languages, and tar-format handling.
- During that path, Automake sets up package metadata, validates out-of-tree build assumptions, resolves helper programs such as `aclocal`, `autoconf`, `automake`, `autoheader`, `makeinfo`, and computes wrapper paths like `CYGPATH_W`.
- `AM_CONDITIONAL` is later called by project macros, including the deferred wrappers in `acinclude.m4`, to materialize `<COND>_TRUE` / `<COND>_FALSE` variables and add a pre-configuration assertion that the conditional was actually defined.
- Auxiliary helper macros such as `AM_AUX_DIR_EXPAND`, `AM_MAINTAINER_MODE`, and `AM_SILENT_RULES` run only when referenced by `configure.ac` or required transitively by `AM_INIT_AUTOMAKE`.

The file’s control flow is therefore transitive and demand-driven: `configure.ac` and project-local macros choose entry points, while `AC_REQUIRE` statements inside this file force prerequisite macro execution in the correct order.

## Dependencies

- Generated against Automake 1.15.1 and Autoconf 2.69, with explicit version strings and warning text embedded near the top of the file.
- Depends on the standard Autoconf M4 environment, including `AC_DEFUN`, `AC_REQUIRE`, `AC_SUBST`, `AC_CONFIG_COMMANDS_PRE`, `AC_MSG_ERROR`, `m4_if`, `m4_ifndef`, `m4_define`, and related primitives.
- Expects standard build helper tools or their `missing` wrappers:
  - `aclocal-1.15`
  - `autoconf`
  - `automake-1.15`
  - `autoheader`
  - `makeinfo`
  - install helper scripts under the auxiliary directory
- Integrates with project-local macros from `acinclude.m4`, because those macros call `AM_CONDITIONAL`, `AM_MAINTAINER_MODE`, and other Automake interfaces defined here.

## Integration Points

- `configure.ac` imports this file automatically as part of the Autoconf/aclocal generation pipeline.
- `acinclude.m4` relies directly on `AM_CONDITIONAL` semantics and `AM_MAINTAINER_MODE`. The project-specific `GLIBCXX_CONDITIONAL` wrapper in `acinclude.m4` is effectively an ordering layer on top of the `AM_CONDITIONAL` implementation here.
- Generated `Makefile.in` files depend on substitutions and dependency-tracking variables originating from these macros.
- The top-level GCC/libstdc++ regeneration workflow uses `aclocal`, `automake`, `autoconf`, and possibly `autoreconf`; this file is one of the generated artifacts that must stay consistent with those tool versions.

## Risks

- Manual edits are fragile because this is generated infrastructure. Changes can be overwritten by regeneration or become inconsistent with the Automake version that produced the file.
- Version skew is a practical risk: the file warns when run with an Autoconf version other than 2.69. Newer tools may work, but subtle macro behavior differences can break configure regeneration or produce different `configure` output.
- `AM_CONDITIONAL` is strict about unconditional definition. Project macros that invoke conditionals only on some branches will fail at configure time, which is why `acinclude.m4` adds a deferred wrapper.
- Because many macros here use `AC_REQUIRE`, local macro changes can have non-obvious ordering side effects across the broader configure graph.

## Test / Build Signals

- Positive signals:
  - `autoreconf` or `autoconf` completes without version-related macro errors.
  - `configure` runs without “conditional was never defined” or missing-helper failures.
  - Generated `Makefile`s reflect expected Automake conditionals and dependency-tracking behavior.
- Negative signals:
  - Warnings or failures about mismatched Autoconf/Automake versions.
  - Missing `aclocal`, `automake`, `makeinfo`, or helper scripts under `ac_aux_dir`.
  - Configure-time errors triggered by `AM_CONDITIONAL` assertions or source-directory sanity checks.
- Practical validation for any change adjacent to this file:
  - Prefer regenerating the build system with the pinned tool versions instead of patching the file by hand.
  - If regeneration is not possible, at minimum run `configure` to confirm the generated macro bundle remains coherent.
