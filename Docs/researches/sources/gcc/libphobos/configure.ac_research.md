# Research: sources/gcc/libphobos/configure.ac

## Purpose
This is the top-level Autoconf input for `libphobos`. It defines how the D runtime (`libdruntime`) and standard library (`libphobos`) are configured, which optional features are enabled, and which generated files and Makefiles are emitted for the build.

## Important APIs/data structures
- Autoconf entry points: `AC_INIT`, `AC_CONFIG_SRCDIR`, `AC_CONFIG_HEADERS`, `AC_CONFIG_FILES`, `AC_OUTPUT`.
- Libtool/Automake integration: `LT_INIT`, `AM_INIT_AUTOMAKE`, `AM_CONDITIONAL`.
- Project macros: `DRUNTIME_*`, `WITH_LOCAL_DRUNTIME`, `GDC_CHECK_COMPILE`, `GCC_CET_FLAGS`, `GCC_BASE_VER`.
- Key substituted variables: `CET_FLAGS`, `DCFG_ENABLE_CET`, `CHECKING_DFLAGS`, `SPEC_PHOBOS_DEPS`, `libtool_VERSION`, `GDCFLAGS`.

## Control flow
- Initializes toolchain detection for assembler, C compiler, and GDC, then verifies that local druntime headers are sufficient to compile D probes.
- Computes shared-library flags, GCC versioned install paths, CPU/OS conditionals, thread model, linker quirks, atomic/backtrace/zlib settings, and valgrind support.
- Decides whether `libphobos` is supported on the host, whether only `libdruntime` should be built, and whether expensive runtime checks should inject `-fassert` or `-fdebug=VALGRIND`.
- Emits generated files including `Makefile`, `libdruntime/gcc/config.d`, `libdruntime/gcc/libbacktrace.d`, `src/libgphobos.spec`, and post-processes generated subdir Makefiles to append `MULTISUBDIR`.

## Dependencies
- Requires Autoconf/Automake/Libtool plus GCC’s `config/*.m4` support files.
- Depends on local `m4/` macros for D language support and druntime feature detection.
- Uses `configure.tgt` to determine host support, and the linker/compiler environment for feature probes.

## Integration points
- Drives both [libdruntime/Makefile.am](/home/sansha-2/Github/learn_compiler/sources/gcc/libphobos/libdruntime/Makefile.am) and [src/Makefile.am](/home/sansha-2/Github/learn_compiler/sources/gcc/libphobos/src/Makefile.am) through substituted conditionals and variables.
- Generates D config modules consumed by druntime sources at compile time.
- Decides whether fallback `drtbegin.o`/`drtend.o` support is required for minfo section bracketing.

## Risks
- Many decisions are compile/link probes; cross builds can disable features conservatively, especially zlib and runtime test-based detection.
- Solaris support is gated by linker TLS behavior, so mis-detected linker capabilities can silently disable `libphobos`.
- Post-processing generated Makefiles is fragile because it relies on Automake output shape and `config-ml.in`.

## Test/build signals
- Explicit sanity check: configuration errors if `stdio.h` cannot be found or GDC cannot compile D code.
- Feature signals appear as substituted flags and booleans in generated files rather than standalone tests here.
- `testsuite/testsuite_flags` is generated and made executable, showing this file also prepares test harness inputs.
