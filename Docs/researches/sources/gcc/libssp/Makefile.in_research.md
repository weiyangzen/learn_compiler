# Research: sources/gcc/libssp/Makefile.in

## Purpose
`sources/gcc/libssp/Makefile.in` is the generated Automake template consumed by `configure` to produce the concrete `libssp` build makefile. It materializes the maintainer intent from `Makefile.am` into full build, dependency-tracking, install, regeneration, and multilib-recursive rules for the `libssp` runtime subtree.

## Important APIs/data structures
- Configuration-substituted variables are the file's main interface: `@CC@`, `@CFLAGS@`, `@LIBTOOL@`, `@target_noncanonical@`, `@toolexeclibdir@`, `@install_sh@`, `@DEPDIR@`, and the various `@..._TRUE@` / `@..._FALSE@` conditional markers.
- Generated object inventories are explicit data structures: `am_libssp_la_OBJECTS`, `libssp_la_OBJECTS`, `am_libssp_nonshared_la_OBJECTS`, and `libssp_nonshared_la_OBJECTS`.
- Build commands are normalized into reusable command variables such as `COMPILE`, `LTCOMPILE`, `LINK`, `libssp_la_LINK`, and `libssp_nonshared_la_LINK`.
- Installation payloads are captured in `toolexeclib_LTLIBRARIES`, `nobase_libsubinclude_HEADERS`, `HEADERS`, and the computed `libsubincludedir`.
- Regeneration state is tracked through `am__aclocal_m4_deps`, `am__configure_deps`, `CONFIG_CLEAN_FILES`, and the maintainer-mode gated targets for `aclocal.m4`, `configure`, `config.h.in`, and `Makefile.in`.
- GCC multilib recursion is represented by `MULTIDO`, `MULTICLEAN`, `MULTIDIRS`, `MULTISUBDIR`, and the `all-multi` / `install-multi` / `*-multi-clean` target family.

## Control flow
- The file begins with Automake helper logic that probes make features, defines install helpers, enumerates configure dependencies, and prepares dependency-tracking support before any project-specific target rules appear.
- Configuration instantiation fills in toolchain, install, and host/target variables, after which the project-specific section declares the same `libssp` and `libssp_nonshared` products found in `Makefile.am`.
- `all: config.h` forces configuration header materialization before normal build work, then delegates to `all-am`.
- Maintainer regeneration targets form one branch of control flow: `$(ACLOCAL_M4)` can rerun `aclocal`, `$(top_srcdir)/configure` can rerun `autoconf`, `$(srcdir)/config.h.in` can rerun `autoheader`, and `$(srcdir)/Makefile.in` can rerun `automake --foreign` when prerequisites change and maintainer mode is active.
- Normal build flow then proceeds through `libssp.la` and `libssp_nonshared.la`, which link from their object lists and dependency lists into `$(toolexeclibdir)` using libtool.
- Pattern rules for `.c.o`, `.c.obj`, and `.c.lo`, plus the specialized `libssp_nonshared_la-ssp-local.lo` rule, inject compiler dependency tracking and libtool compilation behavior into every C source build.
- Install flow splits between code and headers: `install-exec-am` runs `install-exec-local` and `install-toolexeclibLTLIBRARIES`, while `install-data-am` installs the `ssp/*` headers with the nobase directory-preserving header installer.
- The symbol-versioning Sun branch is emitted as a fully conditionalized `ssp.map-sun` recipe near the bottom, so only matching configure results activate the Perl-generated map.
- Final local hooks redirect `all-local`, `install-exec-local`, and the clean family into the multilib recursion targets, making multilib traversal part of the steady-state build path.

## Dependencies
- Depends on `configure` output for virtually every tool and path variable, including compiler, libtool, install helpers, target naming, and conditionals such as `LIBSSP_USE_SYMVER_SUN_TRUE`.
- Declares concrete regeneration dependencies on `aclocal.m4`, many shared GCC/config M4 macro files, `configure.ac`, `configure`, `config.h.in`, and `../multilib.am`.
- Uses local inputs named in the template: the `libssp` C sources, `ssp-local.c`, public `ssp/*.h` headers, `ssp.map`, and `libtool-version`.
- The Sun version-map rule depends on `../contrib/make_sunver.pl` and the resolved library object list.
- Dependency-tracking includes the generated `$(DEPDIR)/*.Plo` files when `AMDEP` is enabled, so incremental rebuild behavior depends on the host compiler's supported dependency mode.

## Integration points
- `Makefile.in` is the bridge between Automake regeneration and the configured build tree; `config.status` instantiates it into the actual `Makefile`.
- The `toolexeclibdir` install path integrates the produced libraries into GCC's target runtime library hierarchy.
- `install-nobase_libsubincludeHEADERS` preserves the `ssp/` subdirectory and integrates those headers into GCC's private target include directory.
- `am__aclocal_m4_deps` ties the subtree to the shared GCC Autotools macro set under `../config` and the top-level libtool macro files.
- The `*-multi` targets integrate the local subtree with GCC's multilib dispatcher, so top-level GCC builds can recurse across multilib variants using a consistent interface.

## Risks
- Because this file is generated, manual edits are fragile and likely to be overwritten the next time maintainers rerun Automake or `config.status`.
- The maintainer regeneration rules depend on a working Autotools toolchain matching the expected macro set; version skew can break regeneration even when ordinary end-user builds still work.
- Dependency tracking has multiple code paths (`fastdep`, `depcomp`, no-dependency mode). Host/compiler mismatches can cause incorrect incremental rebuilds that are hard to diagnose from the local target alone.
- Multilib recursion is attached through local hooks at the bottom of the file. Failures there can look like ordinary local build failures even though the real issue is in the broader GCC multilib environment.
- The install rules assume correct computation of `toolexeclibdir` and `libsubincludedir`; if those are wrong, the build may succeed but GCC runtime/header discovery can fail later.

## Test/build signals
- `all: config.h` and the `stamp-h1` path show that successful configuration-header generation is a prerequisite for any normal build.
- The presence of `@AMDEP_TRUE@` include lines and specialized compile rules is the main signal that Automake dependency tracking is expected to be active in supported builds.
- `check: check-am` exists but adds no libssp-specific tests in this file, which is itself a signal that this subtree's local make template is build/install focused rather than test-heavy.
- `install-exec-local: install-multi` and the related `all-local` / clean hooks are strong evidence that validation should consider multilib recursion, not just the single-variant local library targets.
- The `.NOEXPORT:` footer and jobserver comment on the `*-multi` rules indicate prior build-scaling concerns and provide signals about expected parallel-build behavior.
