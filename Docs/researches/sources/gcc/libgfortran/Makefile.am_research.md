# Research: sources/gcc/libgfortran/Makefile.am

## Purpose
`Makefile.am` is the Automake source for building and installing libgfortran and optional coarray runtime pieces. It centralizes library composition, target-dependent flags, symbol-versioning support, installed headers/modules, and conditional feature slices such as IEEE support, CAF SHMEM, and minimal-runtime mode.

## Important APIs/data structures
- Build-structure variables:
  - `AUTOMAKE_OPTIONS`, `ACLOCAL_AMFLAGS`, `gcc_version`, `LTLDFLAGS`
  - installation locations such as `gfor_cdir`, `cafexeclibdir`, `fincludedir`
- Symbol-versioning logic:
  - `gfortran.ver`, `gfortran.ver-sun`, `version_arg`, `version_dep`
  - conditional branches `LIBGFOR_USE_SYMVER`, `_GNU`, `_SUN`
- Installed public surface:
  - `gfor_c_HEADERS = ISO_Fortran_binding.h`
  - `nodist_finclude_HEADERS` for generated IEEE module files
- Primary libraries:
  - `toolexeclib_LTLIBRARIES = libgfortran.la`
  - `cafexeclib_LTLIBRARIES` entries for `libcaf_single.la` and optional `libcaf_shmem.la`
- Source-group aggregations:
  - `gfor_io_src`, `gfor_io_headers`
  - `gfor_helper_src`, `gfor_ieee_helper_src`, `gfor_ieee_src`
  - `gfor_src`
- Compiler flags:
  - `AM_CPPFLAGS`, `AM_CFLAGS`, `AM_FCFLAGS`, section flags, IEEE flags, Darwin rpath handling

## Control flow
Automake expands this file into `Makefile.in`, then configure-time substitutions and conditional blocks decide which libraries, headers, modules, and source files participate. If symbol versioning is enabled, the build preprocesses `gfortran.map` into `gfortran.ver`, optionally synthesizes a Sun variant, and threads the resulting linker script into `libgfortran.la`. Source lists are extended incrementally based on options like `LIBGFOR_MINIMAL`, `IEEE_SUPPORT`, and `ENABLE_CAF_SHMEM`, producing different runtime footprints from one template.

## Dependencies
- Automake/libtool toolchain plus many configure substitutions such as `@get_gcc_base_ver@`, `@extra_ldflags_libgfortran@`, `$(LIBQUADLIB)`, and target directory variables.
- External helper scripts like `../libtool-ldflags` and `../contrib/make_sunver.pl`.
- The entire libgfortran source tree under `io/`, `intrinsics/`, `runtime/`, `ieee/`, and `caf/`.

## Integration points
- Installs `ISO_Fortran_binding.h`, linking this makefile directly to the public C interop surface.
- Coordinates optional coarray runtimes and IEEE modules with the rest of GCC’s multilib layout.
- References sibling GCC projects such as `libbacktrace`, `libgcc`, and GCC source/config directories through include paths and link dependencies.

## Risks
- This file is a dense configuration hub; small edits can affect install layout, ABI exposure, target portability, or optional feature coverage.
- Conditional source aggregation makes it easy for uncommon configurations to drift untested.
- Symbol-versioning generation is shell- and toolchain-dependent and can fail late in the build.
- Directory and rpath logic is target-sensitive, especially on Darwin and multilib setups.

## Test/build signals
- The strongest signal is successful configure+build across multiple configuration matrices: minimal/non-minimal, IEEE on/off, symbol versioning variants, and CAF SHMEM on/off.
- Install validation should confirm `ISO_Fortran_binding.h` lands in `$(libdir)/gcc/.../include` and generated `.mod` files land in the expected `finclude` directory.
- Link and runtime tests should cover symbol-versioned builds and coarray library availability when enabled.
