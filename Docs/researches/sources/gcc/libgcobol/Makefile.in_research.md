# Research: sources/gcc/libgcobol/Makefile.in

## Purpose

`Makefile.in` is the automake-generated build recipe for `libgcobol`. Its job is to turn configure-time substitutions into a concrete build/install plan for the runtime library, its spec file, and the COBOL compatibility include assets. It is also the top-level signal for whether `libgcobol` is built at all, via the `BUILD_LIBGCOBOL_TRUE` conditionals.

## Important APIs/Data Structures

- Automake variables drive the whole file: `toolexeclib_LTLIBRARIES`, `toolexeclib_DATA`, `nobase_libsubinclude_HEADERS`, `libgcobol_la_SOURCES`, `libgcobol_la_LDFLAGS`, and `libgcobol_la_DEPENDENCIES`.
- Configure substitutions define the external contract: `LIBGCOBOL_VERSION`, `LIBQUAD*`, `LIBXML2_*`, `USE_IEC_60559`, `target_noncanonical`, `toolexeclibdir`, `get_gcc_base_ver`, and `extra_ldflags_libgcobol`.
- The primary build artifact is `libgcobol.la`; the install payload also includes `libgcobol.spec` and COBOL copybooks/UDF sources under the computed `cobol` include directory.

## Control Flow

- `all` depends on `config.h`, then delegates to `all-am`.
- `all-am` builds `libgcobol.la`, `libgcobol.spec`, installed headers, and `config.h` when `BUILD_LIBGCOBOL_TRUE` is enabled.
- `config.status` regenerates `Makefile`, `config.h`, and `libgcobol.spec` from configure outputs.
- Object files are compiled from `.cc` to `.lo` through libtool-aware suffix rules; the final link step builds `libgcobol.la`.
- Install/uninstall targets split execution artifacts (`install-toolexeclibLTLIBRARIES`, `install-toolexeclibDATA`) from data headers (`install-nobase_libsubincludeHEADERS`).
- Clean targets are layered in standard automake style: `mostlyclean`, `clean`, `distclean`, and `maintainer-clean`.

## Dependencies

- Depends on automake/autoconf/libtool machinery through `aclocal.m4`, `configure`, `config.status`, `depcomp`, and libtool rules.
- Pulls compile inputs from runtime sources such as `charmaps.cc`, `constants.cc`, `io.cc`, `xmlparse.cc`, and POSIX shim sources.
- Links explicitly against `-lxml2`, and conditionally against quadmath or IEC 60559 support libraries through `LIBQUADLIB`, `LTLIBICONV`, and related configure substitutions.
- Uses GCC tree-relative helper files such as `../config/*.m4`, `../mkinstalldirs`, and `../depcomp`.

## Integration Points

- Integrates with the surrounding GCC tree by installing into `$(libdir)/gcc/$(target_noncanonical)/$(version)$(MULTISUBDIR)/cobol`.
- Exposes COBOL runtime support files from `posix/cpy`, `posix/udf`, and `compat/gnu` as installable headers/assets.
- Couples directly to `configure.ac` output through substitution variables and generated files like `libgcobol.spec`.
- Establishes the source inventory that downstream link failures, missing symbols, or packaging gaps will reflect.

## Risks

- Because this file is generated, manual edits are fragile and will be overwritten by `automake`.
- `BUILD_LIBGCOBOL_TRUE` gates almost every meaningful rule; misconfigured configure tests can silently skip the runtime.
- The library link line mixes libtool flags, XML, iconv, and quadmath substitutions; configure drift can break link order or platform-specific runtime loading.
- Install paths are GCC-versioned and target-qualified, so version or multilib mismatches can strand runtime assets in the wrong directory.

## Test/Build Signals

- `check` is effectively a no-op here: `check-am` depends only on `all-am`, so this file does not define substantive tests.
- Strong build signals include successful generation of `config.h`, `libgcobol.spec`, `.lo` objects, and `libgcobol.la`.
- Compiler and linker behavior is observable through `AM_CXXFLAGS`, `AM_CPPFLAGS`, `libgcobol_la_LDFLAGS`, and the presence of dependency files under `$(DEPDIR)`.
- The file advertises standard maintainer regeneration paths: `autoconf`, `autoheader`, `aclocal`, and `automake`.
