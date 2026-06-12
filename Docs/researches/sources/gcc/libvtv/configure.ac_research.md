# Research: sources/gcc/libvtv/configure.ac

## Purpose
This Autoconf input defines how `libvtv` is configured inside the GCC tree. It decides whether vtable verification is supported for the host, whether the runtime is enabled at all, where the library will be installed, and whether testsuite makefiles should be emitted.

## Important APIs/Data Structures
- Key Autoconf/Automake interfaces are `AC_INIT`, `AM_ENABLE_MULTILIB`, `AC_ARG_ENABLE`, `AC_CANONICAL_SYSTEM`, `LIBVTV_CONFIGURE`, `GCC_WITH_TOOLEXECLIBDIR`, `GCC_CET_FLAGS`, `AC_CHECK_FUNCS`, and `AC_CONFIG_FILES`.
- Important state variables are `version_specific_libs`, `enable_vtable_verify`, `VTV_SUPPORTED`, `use_vtable_verify`, `toolexecdir`, `toolexeclibdir`, and the `ENABLE_VTABLE_VERIFY` / `VTV_CYGMIN` / `VTV_NO_OBSTACK` conditionals.

## Control Flow
The script first parses user options such as `--enable-version-specific-runtime-libs` and `--enable-vtable-verify`, then canonicalizes the build/host/target triples and imports GCC-wide C++ flag handling.
It sources `configure.tgt` to determine host support, adds a Solaris constructor-priority probe when needed, and only flips `use_vtable_verify=yes` when both support and the user option agree.
Later stages discover toolchain utilities, libtool behavior, libc helpers such as `secure_getenv` and `__fortify_fail`, compute the final install directories, and only generate `testsuite/Makefile` when VTV is supported.

## Dependencies
It depends on GCC's top-level M4 macro collection, `configure.tgt`, Automake/Libtool support, multilib machinery, and compiler feature probes run with the stage compiler.

## Integration Points
The file is the bridge between the standalone `libvtv` sources and GCC's top-level build. Its substitutions feed `Makefile.in` and `testsuite` generation, while its conditionals decide whether the runtime and tests exist at all for a given host.

## Risks
- Host support is intentionally conservative; a failed constructor-priority probe disables the library on Solaris even if other pieces would work.
- `testsuite/Makefile` is only configured when `VTV_SUPPORTED=yes`, so test coverage can disappear entirely on unsupported hosts.
- The file contains duplicated `AC_GNU_SOURCE` / `AC_CHECK_FUNCS` style logic and many GCC-specific macros, so local edits are easy to get wrong outside the full GCC configure context.

## Test/Build Signals
Successful output is a configured `Makefile` plus, when supported, a configured `testsuite/Makefile`. The strongest signals are whether `ENABLE_VTABLE_VERIFY` becomes true and whether the final build exports the runtime and testsuite targets.
