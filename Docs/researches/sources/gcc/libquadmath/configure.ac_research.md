# Research: sources/gcc/libquadmath/configure.ac

## Purpose
This autoconf input defines how `libquadmath` is configured and gated inside the GCC tree. It establishes whether the library can be built on the target, which optional libc/libm capabilities are available, and which install layout and generated files policy should be used.

## Important APIs/Data Structures
- Autoconf/automake entry points: `AC_INIT`, `AC_CONFIG_HEADER`, `AM_INIT_AUTOMAKE`, `AC_CONFIG_FILES`, `AC_OUTPUT`.
- GCC-specific macros: `ACX_NONCANONICAL_TARGET`, `GCC_NO_EXECUTABLES`, `GCC_WITH_TOOLEXECLIBDIR`, `GCC_CET_FLAGS`, `GCC_BASE_VER`, `LIBQUAD_CHECK_MATH_H_SIGNGAM`.
- Build conditionals and substitutions: `BUILD_LIBQUADMATH`, `BUILD_INFO`, `LIBQUAD_USE_SYMVER*`, `GENINSRC`, `toolexecdir`, `toolexeclibdir`, `LIBM`, `XCFLAGS`.
- Feature probes define config macros such as `HAVE_SQRTL`, `HAVE_CBRTL`, `HAVE_PRINTF_HOOKS`, `USE_NL_LANGINFO`, `USE_LOCALECONV`, and `USE_I18N_NUMBER_H`.

## Control Flow
The script canonicalizes the toolchain tuple, sets multilib/runtime-install paths, and rejects non-GCC compilers early. It probes headers and math/fenv functions, tests hidden visibility and symbol-versioning linker support, then performs a compile/link test for `__float128` and `_Complex` quad support to decide `BUILD_LIBQUADMATH`. A second wave of probes enables printf hooks and locale/i18n formatting support, after which target-specific flags, generated-file policy, and the final `Makefile` output are emitted.

## Dependencies
- GNU autoconf, automake, libtool, and GCC tree helper macros.
- Host libc/libm headers and symbols such as `<fenv.h>`, `<printf.h>`, `sqrtl`, `cbrtl`, `feholdexcept`, `register_printf_specifier`, and `nl_langinfo`.
- Target/compiler support for `__float128` and complex quad modes.

## Integration Points
Generated `config.h` and substituted variables drive conditional compilation throughout `libquadmath`, especially math, printf, and locale formatting code. The `BUILD_LIBQUADMATH` conditional is the top-level gate determining whether the library is built at all for a target.

## Risks
Cross-compile behavior is fragile because many probes fall back differently when linking is unavailable. Platform-specific linker/version-script handling, locale hook availability, and the explicit LoongArch rejection in the `__float128` probe are all portability choke points. Installation path logic also depends on multilib and cross-host state, so packaging regressions can come from configuration rather than C sources.

## Test/Build Signals
The file is itself the build signal source: successful configure probes produce `config.h`, automake conditionals, and substituted flags. Negative outcomes disable optional capabilities or the entire library build; failures in compiler, linker, or `__float128` support surface here before any object files are compiled.
