# Research: sources/gcc/libgm2/libm2cor/Makefile.am

## Purpose
This automake source defines how the coroutine support library `libm2cor` is built, linked, and installed within `libgm2`. It selects the Modula-2 coroutine sources, adds the `KeyBoardLEDs.cc` C++ bridge, generates `SYSTEM.def`, and installs the Modula-2 interface files into the compiler runtime tree.

## Important APIs/data structures
- Build toggles and library targets: `if BUILD_CORLIB`, `toolexeclib_LTLIBRARIES = libm2cor.la`.
- Source inventories: `M2DEFS`, `M2MODS`, `libm2cor_la_SOURCES`.
- Include and compiler flag sets: `libm2cor_la_CFLAGS`, `libm2cor_la_M2FLAGS`.
- Generated-file rules: `SYSTEM.def: Makefile` using `tools-src/makeSystem`.
- Install path variables: `libsubdir`, `slibdir`, `toolexeclibdir`, `inst_libdir`, `M2LIBDIR`.

## Control flow
When `BUILD_CORLIB` is enabled, automake builds a libtool library from Modula-2 modules plus `KeyBoardLEDs.cc`. `SYSTEM.def` is generated before compilation, because Modula-2 object rules depend on it. `.mod.lo` files are compiled using `GM2_FOR_TARGET`; `.cc.lo` uses the host C++ compiler. During installation, the `install-data-local` rule copies `.def` and `.mod` files either from the build tree or from the source fallback directory and sets mode `644`.

The file also computes multilib-aware install paths and Darwin-specific link flags. `dummy.c` is injected as a non-distributed extra source so automake emits a link rule for the library.

## Dependencies
- Configure substitutions such as `@slibdir@`, `@toolexeclibdir@`, `@get_gcc_base_ver@`, `@srcdir@`.
- GCC Modula-2 source trees `gm2-libs-coroutines`, `gm2-libs`, and `gm2-libs-iso`.
- `makeSystem` helper script for generating `SYSTEM.def`.
- Libtool, automake, and the target GM2 compiler.

## Integration points
- Consumes variables produced by `configure.ac`.
- Installs metadata and modules under `/m2/m2cor/` in the multilib runtime directory, making them visible to the GM2 compiler.
- Includes headers from `../libm2iso`, showing that coroutine library code reuses ISO runtime interfaces.

## Risks
- The build depends on generated `SYSTEM.def`; if `makeSystem` or `GM2_FOR_TARGET` is wrong, the whole library build fails.
- Install logic is shell-based and duplicated across sibling makefiles, so behavior drift is possible.
- The library blends Modula-2 and C++ compilation paths, which increases sensitivity to toolchain mismatch in cross builds.

## Test/build signals
- `BUILD_CORLIB` must be enabled for any outputs to exist.
- A healthy build produces `libm2cor.la`, `.lo` objects for each listed module/source, and a generated `SYSTEM.def`.
- Successful `install-data-local` copies both `.def` and `.mod` files into `$(inst_libdir)/m2/m2cor/`.
