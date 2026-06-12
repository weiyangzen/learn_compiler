# Research: sources/gcc/libgcobol/configure.ac

## Purpose
`configure.ac` is the Autoconf input for `libgcobol`. It decides whether the runtime library should be built on the current target, discovers required toolchain features, and emits substituted variables and conditionals that downstream `configure` and Automake files consume.

## Important APIs/data structures
- Autoconf/Automake macros drive all behavior: `AC_INIT`, `AC_CANONICAL_SYSTEM`, `AM_ENABLE_MULTILIB`, `GCC_NO_EXECUTABLES`, `AC_PROG_CXX`, `AM_ICONV`, `AC_CHECK_HEADERS`, `AC_SEARCH_LIBS`, and `AM_CONDITIONAL`.
- `BUILD_LIBGCOBOL` is the key conditional. It is enabled only when the target is supported and `__int128` probing succeeds.
- `toolexecdir` and `toolexeclibdir` are the main computed install-path variables, with special handling for cross builds and `--enable-version-specific-runtime-libs`.
- `LIBGCOBOL_VERSION=2:0:0` defines the libtool soname tuple exported into the build.

## Control flow
- Initializes package/config-header metadata and canonical/target triples.
- Parses user-facing options such as `--enable-libgcobol` and `--enable-version-specific-runtime-libs`.
- Freezes linker state for multilib handling, disables executable tests with `GCC_NO_EXECUTABLES`, and switches the language context to C++.
- Detects binutils/libtool/iconv/header support and computes installation directories.
- Sources `configure.tgt`, uses `LIBGCOBOL_SUPPORTED` plus the user option to decide `use_libgcobol`, then compiles a small probe to verify `__int128`.
- Emits conditionals, substituted variables, Darwin-specific linker flags, and libc function availability checks.

## Dependencies
- GCC build-system macros such as `ACX_NONCANONICAL_TARGET`, `GCC_WITH_TOOLEXECLIBDIR`, and `GCC_TRY_COMPILE_OR_LINK`.
- `configure.tgt` for target support policy.
- Autoconf, Automake, Libtool, and iconv detection machinery.
- Host C/C++ toolchain behavior, especially multilib and `__int128` support.

## Integration points
- Governs whether `libgcobol` participates in a larger GCC build at all.
- Produces `config.h`, which implementation files like `gfileio.cc` include.
- Supplies installation-path variables used by runtime library packaging.
- The iconv and header/function probes feed runtime code paths that handle encodings, floating-point environment access, and libc helpers.

## Risks
- Build enablement depends on `configure.tgt` plus the `__int128` probe; unsupported or partially supported targets silently disable the library instead of failing loudly.
- The script assumes GCC-specific build macros and multilib conventions, so portability outside the GCC tree is low.
- `GCC_NO_EXECUTABLES` prevents runtime probes, which is appropriate for cross builds but limits deeper feature validation.
- Darwin handling is special-cased via `-Wl,-U,___cobol_main`; other platform-specific runtime entry quirks may need similar treatment later.

## Test/build signals
- Positive signal: successful Autoconf generation and a configured build where `BUILD_LIBGCOBOL` is true.
- Positive signal: `AC_CACHE_CHECK` reports `libgcobol_cv_have_int128=yes`.
- Negative signal: unsupported target or failed `__int128` check causes the library not to build.
- The presence of `AM_ICONV`, libc symbol checks, and generated `config.h` indicates the runtime is expected to compile conditionally against probed platform features.
