# Research: sources/gcc/libgo/configure.ac

## Purpose
This `autoconf` input drives configuration for GCC's `libgo` runtime and standard library subtree. It establishes the compiler, assembler, linker, installation layout, OS-specific conditionals, and low-level capability probes needed before `libgo` and its testsuite can be built for a given host/target combination.

## Important APIs/Data Structures
The file is organized around `autoconf` and `automake` macros rather than callable functions. Important macro families present here include `AC_ARG_ENABLE`, `AC_ARG_WITH`, `AC_CACHE_CHECK`, `AC_CHECK_FUNCS`, `AC_CHECK_HEADERS`, `AC_CHECK_LIB`, `AC_CHECK_SIZEOF`, `AC_CHECK_TOOL`, `AC_CHECK_TYPE`, `AC_CHECK_TYPES`, and 19 more. User-facing knobs are declared through `werror`, `version-specific-runtime-libs`, while generated conditionals such as `ENABLE_DARWIN_AT_RPATH` feed later `Makefile.am` logic. It also defines platform data like `ALLGOOS` with 18 recognized operating systems and installation-path variables such as `glibgo_toolexecdir`, `glibgo_toolexeclibdir`, and `nover_glibgo_toolexeclibdir`.

## Control Flow
The control flow is configure-time and mostly linear. The script initializes package metadata, discovers build tools, chooses installation directories, handles optional `libffi` and `libatomic` support, maps the target triple to `GOOS`, decides whether tests should use DejaGNU, and then runs cached compiler/assembler/linker feature probes. The tail end emits `config.h`, generates configured makefiles, and post-processes newly created makefiles so multilib installs inherit the correct `MULTISUBDIR` value.

## Dependencies
This file depends on the GNU build-system stack: `autoconf`, `automake`, `libtool`, a C compiler, the Go frontend detected by `AC_PROG_GO`, binutils helpers such as `objcopy`, and host libraries or convenience archives like `libffi` and `libatomic` when enabled. Several probes assume POSIX shell behavior and target-specific toolchain support for TLS, unwind sections, AES instructions, static linking, and COMDAT syntax.

## Integration Points
`configure.ac` feeds `autoreconf` to produce `configure`, emits `config.h`, and configures output files such as `testsuite/Makefile`, `testsuite/libgo-test-support.exp`. The substituted variables and `AM_CONDITIONAL` results are consumed by the `libgo` makefiles and testsuite files, while the custom `AC_CONFIG_COMMANDS` block patches generated makefiles for multilib-aware installation and ABI-baseline handling.

## Risks
This file is sensitive to host triples, compiler quirks, and cached probe results. A new OS or target variant can fail early if `GOOS` mapping is incomplete, feature probes may mis-detect behavior under unusual cross environments, and the manual `sed` rewrite in `AC_CONFIG_COMMANDS` can drift if automake output changes format. Optional library toggles also directly change link behavior, so silent defaults matter.

## Test/Build Signals
The strongest signals are configure-time probe density and explicit failure points. This file contains 18 `AC_CACHE_CHECK` blocks, 16 compile probes, and 1 link probes, plus hard failures such as `AC_MSG_ERROR` for unknown `GOOS` or invalid `--enable-version-specific-runtime-libs` values. Successful builds should therefore leave a populated `config.h`, configured makefiles, and platform-specific feature defines like `USE_LIBFFI`, `SETCONTEXT_CLOBBERS_TLS`, `HAVE_AS_COMDAT_GAS`, or `HAVE_STATIC_LINK` when the toolchain supports them.
