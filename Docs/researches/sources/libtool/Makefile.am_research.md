# Research: sources/libtool/Makefile.am

## Purpose
This is the primary Automake file for GNU Libtool in this source subtree. It orchestrates bootstrap-time generated files, libtool script generation, bundled `libltdl` regeneration, documentation/manpage production, installation/uninstallation layouts, distribution packaging, and the full Libtool testsuite entry points.

## Important APIs/Data Structures
- High-level build graph variables:
  `SUBDIRS`, `DIST_SUBDIRS`, `BUILT_SOURCES`, `CLEANFILES`, and `EXTRA_DIST`.
- Bootstrap/generation helpers:
  `git_version_gen`, `rebuild`, `bootstrap_edit`, `configure_edit`, and `bootstrap_files`.
- Generated targets:
  `$(ltversion_m4)`, `$(ltmain_sh)`, `libtoolize`, `libtool-next-version`, `libtool`, `$(lt_Makefile_am)`, `$(lt_Makefile_in)`, `$(lt_aclocal_m4)`, `$(lt_configure)`, `$(lt_config_h_in)`, `$(notes_txt)`, `$(package_m4)`, and `$(testsuite)`.
- Installation payload lists:
  `pkgaux_scripts`, `pkgaux_data_files`, `pkgmacro_files`, and `pkgltdl_files`.
- Distribution/test targets:
  `dist-hook`, `distcheck-hook`, `check-local`, `installcheck-local`, `check-noninteractive-*`, `check-interactive`, and `clean-local`.

## Control Flow
The file starts with project-wide Automake declarations, then defines bootstrap recipes that materialize versioned/generated artifacts such as `ltversion.m4` and `ltmain.sh`. Those rules use version comparison logic to avoid unnecessary rebuild loops when `configure` dependencies change.

Next it defines the standalone scripts `libtoolize`, `libtool-next-version`, and `libtool`, with `config.status` or inlined source templates as generation mechanisms. It then includes `libltdl/ltdl.mk` and adds custom rules to keep the vendored `libltdl` outputs synchronized, including a filter pass that removes unused auxiliary-script references from the generated libltdl makefile.

Later sections cover documentation generation (`notes.txt`, manpages), installation logic for scripts/macros/libltdl files, dist-time artifact synthesis (`ChangeLog`, `THANKS`, `.version`, `.tarball-version`, `.serial`, README edits for alpha releases), and finally an extensive Autotest-based testsuite. `check-local` and `installcheck-local` run the same suite in uninstalled and installed-tree modes with different environment wiring.

## Dependencies
- Autotools stack: `automake`, `autoconf`, `aclocal`, `autoheader`, `makeinfo`, `help2man`, `sed`, `grep`, shell, git, perl, and assorted helper scripts under `$(aux_dir)`.
- Generated and source templates from `build-aux`, `m4`, `libltdl`, `doc`, and `tests`.
- Relies on repository metadata such as `.git`, `.serial`, `ChangeLog.old`, and `NO-THANKS` when available.

## Integration Points
- Central integration point between Libtool sources, libltdl vendoring, distribution packaging, and the test harness.
- The installation rules determine what downstream projects receive in `aclocaldir`, `pkgdatadir`, and `pkgauxdir`.
- `TESTS_ENVIRONMENT`, `BUILDCHECK_ENVIRONMENT`, and `INSTALLCHECK_ENVIRONMENT` bridge the generated `libtool`/`libtoolize` binaries with the Autotest suite.
- Uses `config.status` and configure substitutions heavily, so it depends on the project’s configure-time variable contract.

## Risks
- The file is highly procedural for a make fragment; subtle dependency-loop avoidance and version checks make maintenance error-prone.
- Generated-file freshness is guarded by handwritten shell logic instead of purely declarative dependencies, so stale artifacts are a real risk if rules are edited incorrectly.
- Installation and distribution sections manipulate large file lists manually; omissions or ordering mistakes can break downstream `libtoolize` behavior.
- Test execution depends on a large exported environment surface, making failures sensitive to build-system changes and host tool availability.

## Test/Build Signals
- Build signals include successful regeneration of `libtool`, `libtoolize`, `ltmain.sh`, `ltversion.m4`, and libltdl auxiliary files without rebuild loops.
- Distribution signals include successful `dist-hook` generation of `ChangeLog`, `THANKS`, `.version`, `.tarball-version`, and README adjustments.
- Test signals come from `check-local`, `installcheck-local`, and specialized noninteractive/interactive targets that run the Autotest suite with explicit environment bindings.
- Failures typically manifest as missing generated files, outdated bootstrap outputs, install/uninstall mismatches, or testsuite errors in either uninstalled or installed modes.
