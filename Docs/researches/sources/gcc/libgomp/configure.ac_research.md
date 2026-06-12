# Research: sources/gcc/libgomp/configure.ac

## Purpose
`configure.ac` is the build-time contract for `libgomp`. It probes host and target capabilities, computes installation paths, selects threading/offload features, and generates the headers and makefiles that the runtime sources depend on.

## Important APIs/Data Structures
- Autoconf/Automake entry macros: `AC_INIT`, `AC_CANONICAL_SYSTEM`, `AM_INIT_AUTOMAKE`, `AM_PROG_LIBTOOL`.
- Feature-selection variables such as `XCFLAGS`, `XPCFLAGS`, `toolexeclibdir`, `enable_shared`, `enable_static`, `link_gomp`, and `libtool_VERSION`.
- Generated OpenMP/Fortran ABI sizing variables: `OMP_LOCK_SIZE`, `OMP_LOCK_ALIGN`, `OMP_NEST_LOCK_SIZE`, `OMP_LOCK_KIND`, `OMP_DEPEND_KIND`, `INTPTR_T_KIND`.
- GCC-specific helper macros and includes: `plugin/configfrag.ac`, `configure.tgt`, `LIBGOMP_CHECK_SYNC_BUILTINS`, `GCC_CHECK_TLS`, `LIBGOMP_ENABLE_SYMVERS`.

## Control Flow
- Initializes package metadata and install-layout options, then canonicalizes build/host/target triples.
- Detects the toolchain (`CC`, `AR`, `RANLIB`, `MAKEINFO`, libtool) and builds up warning/error policy in `XCFLAGS`.
- Probes host services needed by the runtime: pthreads, `clock_gettime`, affinity APIs, TLS, visibility, symbol aliases/versioning, and optional semaphore/futex behavior.
- Imports target-specific configuration through `configure.tgt`, then checks target atomics with `LIBGOMP_CHECK_SYNC_BUILTINS`.
- Computes OpenMP lock and dependency type sizes by compiling against target lock headers, then emits generated files such as `omp.h`, `omp_lib.h`, `omp_lib.f90`, and `libgomp_f.h`.

## Dependencies
- Depends on GCC's shared autoconf macro set, target fragments under `config/`, and plugin config fragments under `plugin/`.
- Uses the selected C and Fortran compilers to prove runtime ABI facts rather than hardcoding them.
- Pulls in system libraries conditionally, especially pthreads and `librt`.

## Integration Points
- Controls which preprocessor symbols the C sources see in `config.h`, including `LIBGOMP_USE_PTHREADS`, `HAVE_SYNC_BUILTINS`, `LIBGOMP_GNU_SYMBOL_VERSIONING`, and affinity/timing feature macros.
- Generates the lock-kind constants consumed by `fortran.c` and the public OpenMP headers.
- Selects testsuite helpers such as `flock` and emits testsuite makefiles.

## Risks
- Build probing is highly host/toolchain sensitive; a false positive or false negative changes runtime code paths materially.
- Lock size/alignment computation is ABI critical for Fortran wrappers and symbol versioning.
- Target fragments can silently reshape available features, especially offload and atomic support.

## Test/Build Signals
- Strong build signal source: nearly every runtime conditional in this subset traces back to a probe or `AC_DEFINE` here.
- Generates `Makefile`, `libgomp.spec`, `omp.h`, `omp_lib.h`, `omp_lib.f90`, and `libgomp_f.h`.
- Explicitly errors out for unsupported pthread, lock-size, or Fortran dependency-kind configurations.
