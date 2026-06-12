# Research: sources/gcc/libphobos/src/Makefile.in

## Purpose
This generated Automake input drives the `libphobos/src` build. It assembles the D compiler and libtool flags used to compile Phobos sources, defines the `libgphobos.la` shared library target, generates the installed `libgphobos.spec` file through `config.status`, and installs the D module source tree into the configured GDC include directory.

## Important APIs/data structures
- `D_EXTRA_DFLAGS` injects D frontend preview switches plus include search roots for `src`, `libdruntime`, and the local build directory.
- `AM_DFLAGS` collects PIC/shared-library flags and configure-derived warning, checking, section, CET, and OS-specific switches.
- `toolexeclib_DATA = libgphobos.spec` and `toolexeclib_LTLIBRARIES = libgphobos.la` define the installed outputs.
- `libgphobos_la_SOURCES = $(ALL_PHOBOS_SOURCES)` binds the library to the very large `PHOBOS_DSOURCES` manifest, which is the effective source inventory for the standard library modules.
- `libgphobos_la_LDFLAGS` adds `-nophoboslib`, `-dstartfiles`, the `../libdruntime/gcc` search prefix, versioning, and optional Darwin `@loader_path` rpath behavior.
- `libgphobos_la_LIBADD` always pulls in `../libdruntime/libgdruntime_convenience.la` and conditionally links `$(LIBZ)` when full Phobos is enabled.
- The `.d.lo` suffix rule compiles D modules with `$(LTDCOMPILE) $(GDCFLAGS) $(MULTIFLAGS) $(D_EXTRA_DFLAGS)`.

## Control flow
- Configure expands placeholders such as compiler paths, warning sets, CET flags, and `ENABLE_LIBDRUNTIME_ONLY_*` conditionals into this file.
- `make` builds `libgphobos.spec` by rerunning `config.status` against `libgphobos.spec.in`.
- The `.d.lo` implicit rule compiles every D module listed in `PHOBOS_DSOURCES` into libtool objects.
- `libtool` links those objects into `libgphobos.la` through the overridden `libgphobos_la_LINK` command so extra link dependencies are preserved.
- `install-toolexeclibLTLIBRARIES` installs the built library into `$(toolexeclibdir)`.
- `install-data-local` iterates `ALL_PHOBOS_INSTALL_DSOURCES`, creates destination directories under `$(gdc_include_dir)`, and installs either build-tree or source-tree copies of each D module.

## Dependencies
- Generated from `src/Makefile.am`, `configure.ac`, `aclocal.m4`, `d_rules.am`, and the various `m4/` and `../config/*.m4` macros listed in `am__aclocal_m4_deps`.
- Build-time tools include `GDC`, `LIBTOOL`, `config.status`, `install-sh`, and standard Automake helpers.
- Runtime library dependencies visible here are `libgdruntime_convenience.la`, optional `LIBZ`, and platform link behavior expressed through `CET_FLAGS`, `OS_DFLAGS`, and Darwin rpath handling.

## Integration points
- Consumes headers/modules from `libdruntime` via include paths and link dependencies.
- Produces `libgphobos.la` and `libgphobos.spec`, which are installed into GCC's tool-exec library area for downstream GDC driver use.
- Exports the Phobos module tree into `$(gdc_include_dir)`, making the installed compiler able to find standard library sources.
- Uses top-level multilib variables such as `MULTIFLAGS`, so it participates in GCC's multi-configuration build layout.

## Risks
- The huge static `PHOBOS_DSOURCES` manifest is generated and hand-expanded into the makefile; if regeneration lags the real source tree, modules can silently stop building or installing.
- The build depends on several configure conditionals (`ENABLE_LIBDRUNTIME_ONLY`, Darwin rpath, CET, OS flags). Misconfigured substitutions change library contents and link behavior materially.
- The custom D suffix rule and overridden link command bypass more generic Automake paths; drift between `Makefile.am` logic and this generated output can be hard to spot in review.
- `install-data-local` installs raw D sources, so an incorrect `gdc_include_dir` or missing source/build-tree file can break downstream imports without failing compilation of the library itself.

## Test/build signals
- Positive build signals are the existence of `libgphobos.la`, `libgphobos.spec`, and installed module files under `$(gdc_include_dir)`.
- `check-am` is only the generic Automake hook here; actual libphobos testing is delegated to the testsuite subtree, so this file is primarily a build/install artifact.
- `clean-toolexeclibLTLIBRARIES` and standard Automake clean targets indicate expected cleanup behavior for the library outputs.
- The presence of `.NOEXPORT` shows the makefile anticipates historical GNU make environment-size failures during large builds.
