# Research: sources/gcc/libiberty/Makefile.in

## Purpose
This generated makefile is the build, archive, install, documentation, and maintenance entry point for `libiberty`. It defines which source files belong to the library, which objects are always required versus conditionally configured, how PIC and `noasan` variants are produced, and how the `testsuite` subdirectory is recursed.

## Important APIs/data structures
- `CFILES` is the canonical source inventory for the library and includes all files in this work item.
- `REQUIRED_OFILES` enumerates objects always archived into `libiberty.a`; in this subset it includes `alloca`, `argv`, `bsearch_r`, `choose-temp`, and `concat`.
- `CONFIGURED_OFILES` enumerates compatibility objects that `configure` may add, including `_doprnt`, `asprintf`, `atexit`, `basename`, `bcmp`, `bcopy`, `bsearch`, `bzero`, `calloc`, and `clock`.
- `TARGETLIB` and `TESTLIB` represent the production archive and a wider archive used for checking configured fallbacks.
- `COMPILE.c` centralizes compiler flags, include paths, warning flags, `_GNU_SOURCE`, and target-specific hardening flags.
- `INSTALLED_HEADERS` defines the public header surface installed alongside the archive.

## Control flow
`all` first ensures `pic/` and `noasan/` directories exist, then builds `libiberty.a`, writes `required-list`, and recurses into `testsuite`. Building `$(TARGETLIB)` archives required, extra, and configured `LIBOBJS`, then optionally repeats the archive operation inside `pic/` and `noasan/`. `$(TESTLIB)` is broader and archives required plus configured fallback objects. Installation dispatches to either `install_to_libdir` or `install_to_tooldir`, copies headers when configured, and repeats across multilib variants. Documentation targets generate info, DVI, PDF, and HTML from texinfo sources. Generated dependency rules at the bottom compile each object in normal, PIC, and `noasan` modes.

## Dependencies
- Autoconf substitutions such as `@CC@`, `@CFLAGS@`, `@LIBOBJS@`, `@PICFLAG@`, and `@NOASANFLAG@` come from `configure`.
- Recursive maintenance depends on `autoconf`, `aclocal`, Perl helper scripts, and texinfo tools.
- Build recursion targets `testsuite`.
- The per-object rules show header-level dependencies for each file in this subset, e.g. `argv.c` depends on `libiberty.h` and `safe-ctype.h`, while `bcmp.c` has only libc-level requirements.

## Integration points
- This file is the bridge between `configure` output and actual archive contents.
- It determines whether the compatibility sources from this subset are merely compiled for testing (`TESTLIB`) or actually shipped in `libiberty.a`.
- The generated `functions.texi` flow uses source comments and `gather-docs`, so public docs for these files are tied back to this build logic.
- Consumers integrating `libiberty.a` rely on the install targets here for headers and multilib layout.

## Risks
- The split between `REQUIRED_OFILES` and `CONFIGURED_OFILES` is easy to misread; a fallback source can exist in-tree but not be linked unless `configure` selects it.
- PIC and `noasan` archives are optional and controlled by substituted flags, so behavior differs by configuration.
- The file is partly generated and partly maintained by helper scripts; manual edits near dependency blocks can be overwritten by `maint-deps`.
- Installation behavior depends on `INSTALL_DEST`, `target_header_dir`, and multilib detection, so packaging bugs can be configuration-specific.

## Test/build signals
- `check` delegates into `testsuite`, while `$(TESTLIB)` indicates the project explicitly tests a superset of compatibility objects.
- `maint-missing`, `maint-undoc`, and `maint-deps` are built-in consistency checks for file lists, documentation coverage, and dependency generation.
- Per-object dependency rules confirm every source in this work item has an explicit compile path.
- Documentation targets and `gather-docs` show that source comments are part of the build signal, not just implementation notes.
