# Research: sources/gcc/libstdc++-v3/po/Makefile.am

## Purpose
Defines the automake source for the `po` subdirectory that builds, checks, installs, and refreshes libstdc++ message catalogs.

## Important APIs/Data Structures
- Variables: `locale_installdir`, `locale_builddir`, `SUFFIXES`, `LOCALE_IN`, `LOCALE_OUT`, `MSGFMT`, `EXTRA_DIST`, `CLEANFILES`.
- Targets: `all-local`, `check`, `install-data-local`, and `pot`.
- Pattern rule: `.po.mo` converts gettext source catalogs into binary `.mo` files.

## Control Flow
`all-local` is gated on `$(USE_NLS)` and builds `$(LOCALE_OUT)` only when NLS is enabled. `check-yes` mirrors the built catalogs into `$(glibcxx_localedir)` so tests run against the build-tree locale layout. `install-data-local-yes` copies the same catalogs into the installation locale tree. The `pot` maintenance target scans the source tree for `__N("...")` markers and updates `po/$(PACKAGE).pot` with `xgettext`.

## Dependencies
Includes `$(top_srcdir)/fragment.am` and depends on gettext tools such as `msgfmt` and `xgettext`, plus helper variables like `mkinstalldirs`, `INSTALL_DATA`, `glibcxx_POFILES`, and `glibcxx_MOFILES`.

## Integration Points
`string_literals.cc`, `POTFILES.in`, and the `.po` catalogs are explicitly distributed here. The `pot` rule integrates directly with source files that contain `__N` translation markers, while `check` integrates with locale-dependent tests by staging the catalogs in the build tree.

## Risks
NLS gating means the directory can appear inert on configurations without gettext support. The `pot` rule uses a recursive grep over the source tree, so false positives or missed markers depend on the exact `__N("...")` pattern. Installation logic assumes locale directory layout and writable staging directories.

## Test/Build Signals
The strongest signals are the `check-yes` staging rule, the `.po -> .mo` transformation, and the inclusion of translation-specific assets in `EXTRA_DIST`. `CLEANFILES = $(LOCALE_OUT)` also indicates the build products expected from this directory.
