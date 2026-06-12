# Research: sources/gcc/libgfortran/configure.ac

## Purpose
This Autoconf input drives configuration of `libgfortran`. It decides install layout, toolchain flags, target feature availability, math/runtime capability probes, host-specific headers, and which conditionalized build paths become visible to generated makefiles and compiled sources.

## Important APIs/Data Structures
- Autoconf/Automake macros such as `AC_INIT`, `AC_CANONICAL_SYSTEM`, `AM_INIT_AUTOMAKE`, `AC_PROG_CC`, `AC_PROG_FC`, `AC_CHECK_FUNCS_ONCE`, `AC_CONFIG_FILES`, and `AM_CONDITIONAL`.
- GCC-specific helper macros including `GCC_TOPLEV_SUBDIRS`, `GCC_WITH_TOOLEXECLIBDIR`, `GCC_CET_FLAGS`, `GCC_CHECK_MATH_FUNC`, `GCC_BASE_VER`, and many `LIBGFOR_*` probes.
- Shell variables exported into the build such as `toolexecdir`, `toolexeclibdir`, `AM_CFLAGS`, `AM_FCFLAGS`, `SECTION_FLAGS`, `IEEE_FLAGS`, `FPU_HOST_HEADER`, and `tmake_file`.

## Control Flow
The script starts by setting package metadata, canonicalizing build/host/target, and computing installation directories with special cases for version-specific runtime libraries and cross builds. It then establishes compiler flags, optional IBM long-double handling on `powerpc64le`, CET propagation, and symbol-versioning support. The middle of the file probes C library functions, pthread/process-shared primitives for `caf_shmem`, large sets of math entry points, floating-point facilities, and target-specific capabilities. The tail sources `configure.host`, exports host-derived headers and IEEE settings, checks a few ABI details such as POSIX `getpwuid_r`, and finally emits `Makefile` plus `libgfortran.spec`.

## Dependencies
- Requires Autoconf, Automake, Libtool, a working C compiler, and a working `gfortran` front end.
- Depends on GCC-provided M4 macros and `configure.host`.
- Probes libc, libm, pthreads, linker behavior, and target CPU/ABI support.

## Integration Points
- Generates `config.h`, `Makefile`, and `libgfortran.spec`.
- Defines feature macros consumed by generated source files, including kind guards such as `HAVE_GFC_REAL_*`, `HAVE_GFC_LOGICAL_*`, and math-function availability like `HAVE_JN`, `HAVE_JNL`, `HAVE_YN`, `HAVE_YNL`.
- Feeds host-specific headers and flags into the libgfortran build graph, which directly affects files in `generated/`.

## Risks
- Probe-heavy logic can silently change behavior across hosts, especially around long-double, IEEE, or symbol-versioning support.
- Cross compilation is fragile because some feature checks cannot execute test binaries.
- The large math probe matrix means missing libc symbols can disable runtime entry points without obvious source changes.

## Test/Build Signals
- Successful `autoconf`/`configure` runs produce `config.h`, `Makefile`, and `libgfortran.spec`.
- Console notices such as `FPU dependent file will be ...` and `Support for IEEE modules: ...` expose host selection decisions.
- Build failures in generated intrinsics often trace back to missing `HAVE_*` macros or incorrectly detected compiler/libm capabilities here.
