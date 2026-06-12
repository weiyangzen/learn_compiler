# Research: sources/gcc/lto-plugin/Makefile.in

## Purpose

`sources/gcc/lto-plugin/Makefile.in` is the Automake-generated build script template for the `lto-plugin` directory. It expands the intent from `Makefile.am` into concrete make targets, install/uninstall/clean rules, dependency placeholders, configure substitutions, and libtool invocation recipes that `configure` turns into the final `Makefile`.

## Important APIs/Data Structures

- Generated build graph variables:
  - `LTLIBRARIES = $(libexecsub_LTLIBRARIES)` and `liblto_plugin_la_OBJECTS = lto-plugin.lo` define the primary target graph.
  - `SOURCES = $(liblto_plugin_la_SOURCES)` records source membership for tag and maintenance targets.
  - `am__installdirs = "$(DESTDIR)$(libexecsubdir)"` tracks install directory creation.
- Configure substitution surface:
  - Standard tool variables such as `CC`, `CPPFLAGS`, `CFLAGS`, `LDFLAGS`, `LIBTOOL`, `INSTALL`, `MKDIR_P`, `SHELL`, and `AWK`.
  - Project-specific substitutions such as `CET_HOST_FLAGS`, `LLVM_CONFIG`, `real_target_noncanonical`, `accel_dir_suffix`, `with_libiberty`, `lt_host_flags`, and `gcc_build_dir`.
- Local authored logic carried forward from `Makefile.am`:
  - `gcc_version`, `libexecsubdir`, `AM_CFLAGS`, `AM_LDFLAGS`, `in_gcc_libs`, `version_arg`, `version_dep`, `liblto_plugin_la_LIBADD`, `liblto_plugin_la_DEPENDENCIES`, `LTLDFLAGS`, and `liblto_plugin_la_LINK`.
- Automake support machinery:
  - `am__make_running_with_option`, verbosity controls `AM_V_*`, install helpers, tag generation helpers, and clean/distclean/maintainer-clean target families.
  - `am__aclocal_m4_deps` and `am__configure_deps` encode regeneration dependencies for `aclocal.m4` and `configure`.
- Conditional expansion markers:
  - Lines like `@LTO_PLUGIN_USE_SYMVER_FALSE@...` and `@LTO_PLUGIN_USE_SYMVER_GNU_TRUE@...` represent configure-time enable/disable splicing of makefile fragments.

## Control Flow

1. `configure` substitutes all `@...@` placeholders, resolves conditional prefixes, and writes the directory-local `Makefile`.
2. `all-am: Makefile $(LTLIBRARIES) config.h all-local` drives the normal build:
   - `liblto_plugin.la` is built from `lto-plugin.lo` plus selected `libiberty` inputs.
   - `all-local` then performs the extra copy into the GCC build tree.
3. The plugin link rule is:
   - `liblto_plugin.la: $(liblto_plugin_la_OBJECTS) $(liblto_plugin_la_DEPENDENCIES) ...`
   - It invokes `$(liblto_plugin_la_LINK) -rpath $(libexecsubdir) ...`.
4. Standard install flow is generated automatically:
   - `install` -> `install-am`
   - `install-am` -> `install-exec-am install-data-am`
   - `install-exec-am` -> `install-libexecsubLTLIBRARIES`
   - `install-libexecsubLTLIBRARIES` creates `$(DESTDIR)$(libexecsubdir)` and installs the libtool module there.
5. Standard uninstall and cleanup flow is also generated:
   - `uninstall-am` -> `uninstall-libexecsubLTLIBRARIES`
   - `clean-am`, `distclean-am`, and `maintainer-clean-am` remove progressively more generated artifacts.
6. The custom post-build mirror rule from `Makefile.am` is preserved near the end of the file:
   - `all-local: $(in_gcc_libs)`
   - `$(in_gcc_libs) : $(gcc_build_dir)/%: %` checks `dlname` and conditionally installs into `gcc_build_dir`.
7. Because `AUTOMAKE_OPTIONS = no-dependencies` was set upstream, dependency-tracking variables like `depcomp` and `am__depfiles_maybe` remain effectively inert in this directory's generated rules.

## Dependencies

- Regeneration dependencies encoded explicitly:
  - `$(top_srcdir)/Makefile.am`
  - `$(top_srcdir)/configure`
  - `$(top_srcdir)/aclocal.m4`
  - Shared macro files under `../config/*.m4`
  - Top-level libtool macro files `../libtool.m4`, `../ltoptions.m4`, `../ltsugar.m4`, `../ltversion.m4`, and `../lt~obsolete.m4`
  - `$(top_srcdir)/configure.ac`
- Build-time dependencies encoded in targets:
  - `lto-plugin.lo`
  - chosen `libiberty` archive variant
  - optional `$(srcdir)/lto-plugin.map`
  - generated `config.h`
- Tooling dependencies:
  - GNU make-compatible features, POSIX shell, sed, awk, install, libtool, compiler driver, and helper scripts like `mkinstalldirs`.

## Integration Points

- Bridges `configure` output into directory-local build behavior through extensive substitution variables and conditionalized make fragments.
- Connects the `lto-plugin` subdirectory to the shared GCC build system via:
  - regeneration dependencies on parent macro/configure files
  - installation into the GCC-style `libexecsubdir`
  - the extra `all-local` copy into `gcc_build_dir`
- Connects to libtool's target model through `LTLIBRARIES`, `.la` targets, `--mode=compile`, `--mode=link`, `--mode=install`, and `--mode=uninstall`.
- Connects to Automake's maintenance ecosystem through standard phony targets, verbosity controls, and dist/clean families even though the directory mainly builds a single plugin module.

## Risks

- The file is generated output, so manual edits are high-risk and likely to be overwritten by `automake`.
- It assumes the configure-time environment supplies many specialized substitutions; if top-level configuration changes, this directory can fail in ways that are hard to diagnose from the generated file alone.
- The custom `all-local` behavior duplicates installation semantics outside the standard `install` target, which can surprise callers expecting `make all` to be side-effect free beyond the build tree.
- The generated install/uninstall logic depends on libtool conventions and `.la` metadata, so toolchain or libtool incompatibilities can surface late.
- Regeneration coupling to multiple parent `*.m4` files means stale generated build files are a practical risk if autotools outputs are not refreshed consistently.

## Test/Build Signals

- Build success signals:
  - `all-am` completes with `liblto_plugin.la` built and `all-local` finished.
  - `install-libexecsubLTLIBRARIES` successfully creates `$(DESTDIR)$(libexecsubdir)` and installs the plugin.
  - `clean`, `distclean`, and `maintainer-clean` complete without stale target references.
- Embedded diagnostics:
  - Verbose builds can be forced with `make V=1`; reduced output with `V=0` is supported by the generated `AM_V_*` machinery.
  - The custom copy rule emits `WARNING: ... is static, not copying ...` when the `.la` metadata lacks a `dlname`.
  - Regeneration dependencies in `am__aclocal_m4_deps` and `am__configure_deps` act as signals of what must be rebuilt when autotools inputs change.
- There are no explicit runtime tests in this file; observable signals are make-target completion, libtool install/uninstall behavior, and whether the mirrored plugin artifact appears in `gcc_build_dir`.
