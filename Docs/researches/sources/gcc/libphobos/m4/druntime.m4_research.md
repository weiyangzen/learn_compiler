# Research: sources/gcc/libphobos/m4/druntime.m4

## Purpose
This file collects general-purpose druntime configuration macros for warning policy, absolute source/build path capture, multilib handling, install directory computation, and section-flag probing.

## Important APIs/data structures
- Macros: `DRUNTIME_WERROR`, `DRUNTIME_CONFIGURE`, `DRUNTIME_MULTILIB`, `DRUNTIME_INSTALL_DIRECTORIES`, `DRUNTIME_SECTION_FLAGS`.
- Key substituted variables: `WERROR_FLAG`, `libphobos_builddir`, `libphobos_srcdir`, `multilib_arg`, `libphobos_toolexecdir`, `libphobos_toolexeclibdir`, `gdc_include_dir`, `SECTION_FLAGS`.

## Control flow
- `DRUNTIME_WERROR` maps `--enable-werror` into `-Werror`.
- `DRUNTIME_CONFIGURE` canonicalizes source/build paths and stores them for generated files.
- `DRUNTIME_INSTALL_DIRECTORIES` computes version-specific vs shared install locations, cross-host placement, and the D include directory.
- `DRUNTIME_SECTION_FLAGS` temporarily augments GDC flags and probes whether function/data section splitting is supported.

## Dependencies
- Requires `AC_PROG_GDC`, GCC helper macros like `GCC_WITH_TOOLEXECLIBDIR`, and `WITH_LOCAL_DRUNTIME` for local-header D probes.
- Uses the GCC `BASE-VER` file to determine installation version paths.

## Integration points
- Heavily consumed by `configure.ac`.
- Its substituted directories and flags feed both druntime and Phobos Makefiles, generated D config modules, and install logic.

## Risks
- Install path logic combines multilib, cross-host, and version-specific toggles; subtle path regressions are easy when toolchain layout changes.
- The section-flags probe uses a compile-only heuristic, which may not catch linker or platform caveats.

## Test/build signals
- Build signals are mostly substituted variables visible in generated Makefiles and specs.
- `SECTION_FLAGS` only appears when the compiler probe succeeds, so its presence/absence is meaningful for code-size and linker behavior.
