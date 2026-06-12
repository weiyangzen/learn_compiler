# Research: sources/gcc/libstdc++-v3/acinclude.m4

## Purpose

`acinclude.m4` is the primary libstdc++ autoconf macro library. It defines the project-specific `GLIBCXX_*` macro layer used by `configure.ac` to detect target properties, choose optional library features, generate preprocessor defines, compute installation paths, and expose Automake conditionals for subdirectories such as `src`, `libsupc++`, `doc`, `python`, and `testsuite`. In practice, this file is the policy and probe catalog that turns GCC top-level configuration state plus target/compiler/linker capabilities into the concrete libstdc++ build configuration.

## Important APIs / Data Structures

- `GLIBCXX_CONDITIONAL` and `GLIBCXX_EVALUATE_CONDITIONALS`: wrappers around `AM_CONDITIONAL` that defer evaluation by diverting macro expansion until the end of configure processing. This is used when later macros can still mutate the variables tested by the conditional.
- `GLIBCXX_CONFIGURE`: bootstrap macro that establishes absolute source/build paths, accepts top-level options such as `--with-target-subdir`, `--with-cross-host`, `--with-newlib`, `--with-picolibc`, discovers toolchain helpers, probes libc flavor (`__UCLIBC__`, `__BIONIC__`), and sources `configure.host` through `GLIBCXX_CHECK_HOST`.
- `GLIBCXX_CHECK_*` family: capability probes for compiler, linker, OS, libc, filesystem, threading, entropy, locale, timing, random, alignment, stdio, debugging, and ABI details. Most use `AC_CACHE_CHECK`, `AC_TRY_COMPILE`, `AC_TRY_LINK`, or `GCC_TRY_COMPILE_OR_LINK`.
- `GLIBCXX_ENABLE` plus many `GLIBCXX_ENABLE_*` macros: generic option parser and feature toggles for C99 support, locale model, allocator choice, debug mode, hosted/freestanding mode, wchar_t, symbol versioning, dual ABI, filesystem TS, backtrace, Python bindings, warning policy, and others.
- Substituted variables and output state:
  - Paths: `glibcxx_builddir`, `glibcxx_srcdir`, `toplevel_builddir`, `toplevel_srcdir`
  - Makefile inputs: `GLIBCXX_INCLUDES`, `TOPLEVEL_INCLUDES`, `OPTIMIZE_CXXFLAGS`, `WARN_FLAGS`, `gxx_include_dir`, `glibcxx_toolexecdir`, `glibcxx_toolexeclibdir`
  - Link/config controls: `SECTION_FLAGS`, `SECTION_LDFLAGS`, `OPT_LDFLAGS`, `SYMVER_FILE`, `libtool_VERSION`
  - Numerous `AC_DEFINE` feature macros such as `_GLIBCXX_SYMVER`, `_GLIBCXX_USE_REALPATH`, `_GLIBCXX_SIZE_T_IS_UINT`, `_GLIBCXX_PTRDIFF_T_IS_INT`
- Cache variables act as the file’s effective data store, e.g. `glibcxx_cv_c99_math_cxx98`, `glibcxx_cv_have_attribute_visibility`, `glibcxx_cv_copy_file_range`, `glibcxx_cv_size_t_mangling`.

## Control Flow

The file is organized as a macro toolbox consumed by `configure.ac`, not as a single linear script. Its effective flow starts with `GLIBCXX_CONFIGURE`, which establishes directory variables, tool lookups, and host/libc classification. Later configuration stages call targeted probe macros:

- Compiler and linker setup:
  - `GLIBCXX_CHECK_COMPILER_FEATURES` checks section-splitting flags.
  - `GLIBCXX_CHECK_LINKER_FEATURES` normalizes GNU-vs-non-GNU linker state, derives a numeric linker version, identifies gold/mold/Wild, and conditionally enables `--gc-sections` and related link flags.
- Export/setup phase:
  - `GLIBCXX_EXPORT_INCLUDES`, `GLIBCXX_EXPORT_FLAGS`, and `GLIBCXX_EXPORT_INSTALL_INFO` compute include paths, warning/optimization defaults, and install destinations that must match GCC’s broader runtime layout.
- Feature-selection phase:
  - `GLIBCXX_ENABLE_*` macros parse user options and target defaults, often feeding `GLIBCXX_CONDITIONAL` so Automake subdirectories can be included or excluded later.
- Capability-probe phase:
  - `GLIBCXX_CHECK_*` macros compile/link tiny fragments to determine availability of system APIs, libc behavior, atomics, thread primitives, filesystem calls, entropy sources, symbol versioning directives, ABI details, and similar low-level dependencies.
- ABI/versioning phase:
  - `GLIBCXX_ENABLE_SYMVERS`, `GLIBCXX_ENABLE_LIBSTDCXX_DUAL_ABI`, `GLIBCXX_DEFAULT_ABI`, `GLIBCXX_CHECK_SIZE_T_MANGLING`, and `GLIBCXX_CHECK_EXCEPTION_PTR_SYMVER` coordinate exported symbol policy and compatibility defines used later by ABI support sources.

The macros are intentionally order-sensitive in places. Examples called out by the file itself include symbol-version decisions depending on linker probing and gthread checks depending on thread model setup and symbol-versioning state.

## Dependencies

- Autoconf/Automake M4 primitives: `AC_DEFUN`, `AC_ARG_ENABLE`, `AC_ARG_WITH`, `AC_SUBST`, `AC_DEFINE`, `AC_CACHE_CHECK`, `AC_TRY_COMPILE`, `AC_TRY_LINK`, `AM_CONDITIONAL`, `AM_MAINTAINER_MODE`.
- GCC/libtool macros and top-level config state:
  - `GCC_TRY_COMPILE_OR_LINK`
  - `GCC_WITH_TOOLEXECLIBDIR`
  - `GCC_PROG_GNU_CXXFILT`
  - `GCC_AC_THREAD_MODEL`, `GCC_AC_THREAD_HEADER`
  - `configure.host`, `target_os`, `target`, `host_alias`, `gcc_version`, `enable_shared`, `gcc_no_link`
- External tools invoked by configure snippets:
  - `$CXX`, `$CC`, `$LD`, `$AWK`, `grep`, `sed`
- System headers and libraries used by probe fragments:
  - `unistd.h`, `sys/stat.h`, `dirent.h`, `fcntl.h`, `sys/sendfile.h`, `utime.h`, `math.h`, `stdlib.h`, and others
  - math library `-lm` for some C99 checks

## Integration Points

- GCC top-level build:
  - `GLIBCXX_EXPORT_INSTALL_INFO` explicitly states that its directory logic must stay aligned with `gcc/configure.ac` and `config/gxx-include-dir.m4`.
  - Thread setup relies on libgcc headers and GCC thread model macros.
- Host-specific configuration:
  - `GLIBCXX_CHECK_HOST` sources `config/configure.host` to map platform information into include directories and flags.
- ABI support sources:
  - Symbol-version and mangling checks generate defines consumed by ABI compatibility files under `config/abi/` and source files such as `src/compatibility.cc`.
- Automake subdirectory control:
  - `GLIBCXX_CONDITIONAL` outputs drive conditional inclusion of library components, tests, documentation, Python support, Filesystem TS, dual ABI, visibility, and symbol-versioning paths.
- Generated headers/config:
  - Many `AC_DEFINE` results flow into `config.h`-style generated headers that gate libstdc++ implementation code at compile time.

## Risks

- High coupling to toolchain versions: the file encodes assumptions about Autoconf idioms, linker version parsing, libtool internals, and GCC helper macros. A local change can silently alter configuration on only a narrow set of targets.
- Order dependence: several macros require earlier probes or option parsing to have run. Reordering calls in `configure.ac` can create stale conditionals or invalid defaults.
- Probe fragility: compile/link checks often rely on exact headers, macros, and linker behavior. Cross-compilation, unusual sysroots, or non-GNU toolchains can produce false positives or false negatives.
- ABI hazards: symbol-versioning, size_t/ptrdiff_t typing, and dual-ABI decisions feed exported ABI. Incorrect results can break binary compatibility rather than only changing build behavior.
- Platform sprawl: the file contains many target-specific branches. Small edits should be evaluated for non-Linux and non-GNU-linker targets, not only the local host.

## Test / Build Signals

- Positive signals:
  - Successful `autoreconf`/`autoconf` regeneration without M4 errors.
  - `configure` emits expected notices for CPU/OS config directories, visibility support, symbol versioning mode, filesystem support, and ABI defaults.
  - Generated `Makefile`s and config headers contain expected substituted paths, conditionals, and `#define`s.
- Negative signals:
  - `configure` failures around missing required macros, malformed `AM_CONDITIONAL` state, or unsupported enable/with option values.
  - Unexpected fallback to `enable_symvers=no`, disabled threads/filesystem/backtrace support, or wrong install directories.
  - ABI-related compile failures later in `config/abi` or `src/compatibility.cc` when `_GLIBCXX_SIZE_T_IS_UINT`, `_GLIBCXX_PTRDIFF_T_IS_INT`, or mangling decisions do not match the target ABI.
- Practical build validation:
  - Re-run `configure` for at least one hosted GNU/Linux target and one cross or alternate-target configuration if the file changes.
  - Inspect generated config headers and symbol-version selections before trusting a full library rebuild.
