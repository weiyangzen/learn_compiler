# Research: sources/icecream/m4/pkg.m4

## Purpose
This file vendors the standard `pkg-config` Autoconf macro set used during Icecream configuration. It gives `configure.ac` reusable macros for locating `pkg-config`, checking module presence, collecting compiler/linker flags, and defining optional feature toggles.

## Important APIs/Data Structures
- Version/bootstrapping macros:
  - `PKG_PREREQ`
  - `PKG_PROG_PKG_CONFIG`
- Module-query macros:
  - `PKG_CHECK_EXISTS`
  - `PKG_CHECK_MODULES`
  - `PKG_CHECK_MODULES_STATIC`
  - `PKG_CHECK_VAR`
- Install-path macros:
  - `PKG_INSTALLDIR`
  - `PKG_NOARCH_INSTALLDIR`
- Optional-feature helpers:
  - `PKG_WITH_MODULES`
  - `PKG_HAVE_WITH_MODULES`
  - `PKG_HAVE_DEFINE_WITH_MODULES`
- Internal helpers:
  - `_PKG_CONFIG`
  - `_PKG_SHORT_ERRORS_SUPPORTED`

## Control Flow
1. During `autoconf`/`configure` generation, projects import these M4 definitions.
2. `PKG_PROG_PKG_CONFIG` locates the `pkg-config` executable and checks its minimum version.
3. Higher-level macros call `_PKG_CONFIG` or `PKG_CHECK_EXISTS` to fetch `--cflags`, `--libs`, or custom variables for named modules.
4. Error branches either populate helpful diagnostics or fail configuration, depending on the macro and caller-provided actions.
5. The `PKG_WITH_MODULES` family merges `--with-foo` options with `pkg-config` probing, then optionally emits Automake conditionals and C preprocessor defines.

## Dependencies
- Depends on Autoconf/Automake M4 primitives such as `AC_DEFUN`, `AC_REQUIRE`, `AC_ARG_VAR`, `AC_MSG_*`, `AS_CASE`, `AS_IF`, and `AM_CONDITIONAL`.
- Requires a working `pkg-config` binary at configure time for module resolution.

## Integration Points
- Used indirectly by Icecream’s build system to detect optional libraries and populate `*_CFLAGS` / `*_LIBS` substitutions consumed by `Makefile.am`.
- Controls install-path substitution for generated `.pc` files such as `icecc.pc`.
- The optional-feature macros are a bridge from configure-time dependency discovery into both Automake conditionals and `config.h` feature defines.

## Risks
- This is a vendored copy of upstream macros; local project expectations can drift from macro behavior when upgrading Autoconf or `pkg-config`.
- Configuration failures can be confusing if environment overrides (`PKG_CONFIG_PATH`, `FOO_CFLAGS`, `FOO_LIBS`) are inconsistent with what these macros expect.
- Since it is generic infrastructure, accidental local edits can affect many configure checks at once.

## Test/Build Signals
- Strong build signal: if `autoreconf`/`configure` can still discover dependencies and emit correct flags, this macro set remains compatible with the project.
- `PKG_CHECK_MODULES` and related diagnostics are the primary failure surface when optional compression, capability, or archive libraries are missing.
- No runtime effect after configuration; validation is entirely in the build/bootstrap phase.
