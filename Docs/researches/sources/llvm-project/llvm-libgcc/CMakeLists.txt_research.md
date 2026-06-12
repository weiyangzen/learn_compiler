# Research: sources/llvm-project/llvm-libgcc/CMakeLists.txt

## Purpose
Defines the llvm-libgcc runtime build, a compatibility package that combines compiler-rt builtins and libunwind into libgcc-family names for distributors that must satisfy libgcc/libgcc_s expectations.

## Important APIs/Data Structures
Important CMake variables include `LLVM_LIBGCC_EXPLICIT_OPT_IN`, `LLVM_LIBGCC_LIBRARY_DIR`, `LLVM_LIBGCC_INSTALL_LIBRARY_DIR`, `LLVM_LIBGCC_COMPILER_RT_PATH`, and `LLVM_LIBGCC_LIBUNWIND_PATH`. Targets include `gcc_s.ver` and aggregate target `llvm-libgcc`.

## Control Flow
Configuration rejects casual builds unless explicitly opted in and forbids simultaneous top-level compiler-rt or libunwind builds. It configures output directories, enables compiler-rt builtins, builds libunwind static/shared, preprocesses `gcc_s.ver.in`, links `unwind_shared` with compiler-rt objects and a version script, then creates libgcc symlinks.

## Dependencies
Depends on CMake runtime infrastructure, compiler-rt, libunwind, GNUInstallDirs, compiler-rt helper functions such as `construct_compiler_rt_default_triple`, and linker support for `--version-script`.

## Integration Points
Installs `libgcc.a`, `libgcc_eh.a`, and `libgcc_s.so*` symlinks beside libunwind and compiler-rt builtins so downstream systems can resolve GCC runtime names to LLVM runtimes.

## Risks
The build is intentionally distro-focused and can clash with normal compiler-rt/libunwind builds. Linker options are ELF-oriented. Install path rewriting around target triples and `clang` path detection is subtle.

## Test/Build Signals
Build signal is successful creation of `unwind_shared`, `unwind_static`, `clang_rt.builtins-*`, `gcc_s.ver`, and the libgcc symlinks. Install signal is the `llvm-libgcc` component containing libraries and symlink files.
