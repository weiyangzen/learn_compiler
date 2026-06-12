# Research: sources/gcc/lto-plugin/configure.ac

**Purpose**

- Defines the Autoconf configuration logic for the GCC LTO linker plugin.
- Detects host capabilities needed to build a shared plugin library and exports substituted variables consumed by the plugin `Makefile`.

**Important APIs/data structures**

- Autoconf/Automake macros: `AC_INIT`, `AC_CANONICAL_SYSTEM`, `AM_INIT_AUTOMAKE`, `AC_PROG_CC`, `AC_CONFIG_FILES`, `AC_OUTPUT`.
- GCC-specific macros: `GCC_TOPLEV_SUBDIRS`, `GCC_BASE_VER`, `GCC_CET_HOST_FLAGS`, `ACX_LT_HOST_FLAGS`, `ACX_PROG_CC_WARNING_OPTS`.
- Substituted outputs include `with_libiberty`, `ac_lto_plugin_ldflags`, `ac_lto_plugin_extra_ldflags`, `gcc_build_dir`, `accel_dir_suffix`, and `real_target_noncanonical`.

**Control flow**

- Initializes package metadata, compiler detection, large-file support, and warning flags.
- Probes whether `-static-libgcc` is linkable and folds the result into libtool-compatible linker flags.
- Handles optional `--enable-host-bind-now` and CET host flags.
- Computes build-directory paths, accelerator/offload path suffixes, and base GCC version.
- Probes symbol-versioning support, first with GNU linker syntax and then Solaris syntax, and records Automake conditionals for each case.
- Enables pthread-based locking only for selected hosts and only if `pthread.h` is available.
- Finalizes libtool integration, integer/wait header checks, `Makefile`, and `config.h`.

**Dependencies**

- Requires Autoconf, Automake, Libtool, and GCC's custom `m4` macro set.
- Depends on host linker behavior for `--version-script`, `-M`, `-fPIC`, `-shared`, and `-static-libgcc`.
- Feeds compile-time feature macros such as `HAVE_PTHREAD_LOCKING` into the C plugin implementation.

**Integration points**

- Produces `config.h` values consumed by [lto-plugin.c](/home/sansha-2/Github/learn_compiler/sources/gcc/lto-plugin/lto-plugin.c).
- Exposes Automake conditionals that determine whether the final plugin build uses symbol versioning and Darwin `@rpath` handling.
- Coordinates with top-level GCC build layout through `gcc_build_dir` and accelerator target naming.

**Risks**

- Linker capability probes are fragile across unusual host toolchains; false negatives disable optimizations or symbol versioning.
- Host selection for pthread locking is intentionally narrow; unsupported-but-capable platforms may run without locking.
- Generated outputs depend on GCC-local macros, so moving this file outside the GCC tree would break configuration.

**Test/build signals**

- Successful `configure` should emit decisions for `-static-libgcc` and symbol versioning.
- The resulting `config.h` should define threading and type macros expected by the plugin.
- Build failures here usually surface as missing substituted variables, failed shared-library links, or absent `config.h` definitions downstream.
