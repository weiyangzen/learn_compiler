# Research: sources/gcc/libstdc++-v3/configure.ac

## Purpose
`configure.ac` is the top-level autoconf recipe for `libstdc++-v3`. It determines whether the library is being built natively or in a cross configuration, selects feature probes and policy toggles, exports target-specific paths and flags into generated makefiles, and defines which generated files must exist before the build can proceed. In practice it is the control-plane entry point that turns GCC/libstdc++ configuration macros into `config.h`, `Makefile`s, helper scripts, and the generated header tree.

## Important APIs and data structures
- Autoconf entry macros: `AC_INIT`, `AC_CONFIG_SRCDIR`, `AC_CONFIG_HEADER`, `AC_CANONICAL_SYSTEM`, `AC_OUTPUT`.
- Automake/libtool integration: `AM_ENABLE_MULTILIB`, `AM_INIT_AUTOMAKE`, `AM_PROG_LIBTOOL`, `ACX_LT_HOST_FLAGS`, `AM_CONDITIONAL`.
- Libstdc++ configuration macros: `GLIBCXX_CONFIGURE`, `GLIBCXX_ENABLE_*`, `GLIBCXX_CHECK_*`, `GLIBCXX_EXPORT_*`, `GLIBCXX_CONFIGURE_TESTSUITE`, `GLIBCXX_EVALUATE_CONDITIONALS`.
- Exported substitution variables: `ATOMICITY_SRCDIR`, `ATOMIC_WORD_SRCDIR`, `CPU_DEFINES_SRCDIR`, `OS_INC_SRCDIR`, `ERROR_CONSTANTS_SRCDIR`, `ABI_TWEAKS_SRCDIR`, `CPU_OPT_EXT_RANDOM`, `CPU_OPT_BITS_RANDOM`, `EXTRA_CFLAGS`, `EXTRA_CXX_FLAGS`, `tmake_file`.
- Shell-state flags: `GLIBCXX_IS_NATIVE`, `os_is_darwin`, `multilib_arg`, and `glibcxx_include_dir_notparallel`.

## Control flow
The file starts by canonicalizing build/host/target triples and deciding whether the current run is native. Non-native builds mostly disable link-time probes via `GCC_NO_EXECUTABLES`, except for Darwin cross builds where matching host/target OS versions still count as effectively native. It then initializes the compiler and large-file configuration, runs `GLIBCXX_CONFIGURE` to import host-specific decisions, and sets up libtool state and PIC/shared-library flags.

The middle section is a long feature-selection pipeline. It first enables coarse runtime modes such as hosted/freestanding, verbose termination, threads, PCH, atomic builtins, decimal float, float128, allocator mode, debug settings, parallel mode, extern templates, and Python hooks. It then layers in probe macros for compiler features, headers, math support, filesystem, threading APIs, entropy/random providers, clock APIs, backtrace support, exception machinery, text encoding, stdio locking, documentation tooling, and testsuite configuration.

The tail end exports all resolved target-specific directories and flags via `AC_SUBST`, resolves multilib state, emits install/include metadata, and registers generated outputs with `AC_CONFIG_FILES`. A notable post-processing hook rewrites each generated subdirectory `Makefile` to strip automake’s simulated VPATH prefix and append a correct `MULTISUBDIR` computed through `config-ml.in`. Finally, `AC_CONFIG_COMMANDS([generate-headers], [(cd include && ${MAKE-make} pch_build= )])` forces the include tree to be materialized during configuration, and `AC_OUTPUT` writes all configured artifacts.

## Dependencies
- Autoconf/automake/libtool macro stacks from GCC’s shared `config/` and `libtool` files.
- `crossconfig.m4`, `linkage.m4`, and `acinclude.m4` for the project-specific probe macros expanded here.
- GCC top-level files such as `gcc/DATESTAMP`, `gcc/BASE-VER`, `config-ml.in`, and `libgcc` thread headers indirectly consumed by generated makefiles.
- The `include/` subdirectory build, which is invoked immediately by the `generate-headers` config command.

## Integration points
- Produces `config.h`, the top-level `Makefile`, many subdirectory `Makefile`s, helper scripts, and `src/libbacktrace/backtrace-supported.h`.
- Feeds `include/Makefile.am`/`Makefile.in` through `AC_SUBST` and `AM_CONDITIONAL` values that select header sets, PCH behavior, ABI toggles, symbol visibility, and host-specific generated headers.
- Coordinates with `crossconfig.m4` and host config fragments so platform decisions are shared across the whole library build.
- Provides the testsuite and install layout with multilib-aware variables and exported include/flag metadata.

## Risks
- The build/native/cross distinction is subtle; incorrect host/target assumptions can silently disable executable probes or misclassify a cross build as native.
- Many results are macro-driven and order-sensitive. Moving a probe earlier or later can change which compiler, language mode, or headers it uses.
- The generated-subdir `Makefile` rewrite is a fragile text transformation over automake output; changes in automake formatting can break the sed patching or `MULTISUBDIR` injection.
- This file is a convergence point for ABI flags such as dual ABI, namespace versioning, float128, and long-double compatibility; mistakes propagate into installed headers and binary compatibility.

## Test/build signals
- Presence of `AC_CONFIG_FILES(...)`, `AC_CONFIG_COMMANDS([generate-headers], ...)`, and `AC_OUTPUT` shows it is exercised on every configure run.
- `GLIBCXX_CONFIGURE_TESTSUITE` and documentation-tool probes indicate downstream consumers expect successful configure-time feature detection, not just compilation.
- The explicit include-tree generation step is a strong signal that configuration success is validated by whether header generation rules in `include/` can run immediately.
