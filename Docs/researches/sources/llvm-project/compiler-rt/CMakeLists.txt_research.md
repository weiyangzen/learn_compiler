# Research: sources/llvm-project/compiler-rt/CMakeLists.txt

## Purpose
This is the top-level CMake build script for compiler-rt. It configures standalone or LLVM-integrated builds, target/toolchain detection, runtime feature options, compiler/linker flags, testing support, libc++/lld discovery, and subdirectory inclusion for compiler-rt components.

## Important APIs/data structures
- Project setup variables include `COMPILER_RT_STANDALONE_BUILD`, `COMPILER_RT_SOURCE_DIR`, `COMPILER_RT_BINARY_DIR`, `COMPILER_RT_DEFAULT_TARGET_TRIPLE`, and `COMPILER_RT_DEFAULT_TARGET_ARCH`.
- Major options include `COMPILER_RT_BUILD_BUILTINS`, `COMPILER_RT_BUILD_SANITIZERS`, `COMPILER_RT_BUILD_XRAY`, `COMPILER_RT_BUILD_LIBFUZZER`, `COMPILER_RT_BUILD_PROFILE`, `COMPILER_RT_BUILD_MEMPROF`, `COMPILER_RT_BUILD_ORC`, `COMPILER_RT_BUILD_GWP_ASAN`, and many sanitizer/libc++/unwinder toggles.
- Important flag lists include `SANITIZER_COMMON_CFLAGS`, `SANITIZER_COMMON_LINK_FLAGS`, `COMPILER_RT_COMMON_CFLAGS`, `COMPILER_RT_COMMON_LINK_FLAGS`, `COMPILER_RT_UNITTEST_CFLAGS`, and `COMPILER_RT_UNITTEST_LINK_FLAGS`.
- Test support variables cover `COMPILER_RT_CAN_EXECUTE_TESTS`, `LLVM_LIT_ARGS`, GoogleTest/GoogleMock paths, and test compiler flags.

## Control flow
- Establishes minimum CMake version, policy settings, standalone project mode, module paths, and shared runtimes-libc integration.
- Includes platform/toolchain modules, probes `--no-default-config`, declares build options, and constructs the default target triple/architecture.
- Configures Android, Fuchsia, Apple, MSVC, GPU, unwind, C++ ABI, builtins, atomic, PGO, CET, TLS, visibility, debug-info, warning, and link-library behavior.
- Sets up unit-test and lit support, locates optional in-tree libc++/libc++abi and lld, declares symbolizer options, and then enters `include`, `lib`, optional `unittests`/`test`, and `tools` subdirectories.

## Dependencies
- Depends on LLVM common CMake modules, compiler-rt custom modules (`base-config-ix`, `CompilerRTUtils`, `config-ix`), Python, optional libtool, optional libc++/libc++abi/lld source trees, and platform toolchains.
- Many branches depend on CMake-probed variables such as `COMPILER_RT_HAS_*` flags.

## Integration points
- Can be built standalone or as part of LLVM/runtimes, adapting module paths and Python/lit behavior accordingly.
- Exposes common compile/link/test variables consumed by compiler-rt subdirectories and runtime-specific CMake files.
- Integrates with LLVM's third-party GoogleTest tree and lit test infrastructure.

## Risks
- This file is the central option and flag graph; changes can affect every compiler-rt runtime.
- Platform-specific branches for Android, Apple, Fuchsia, MSVC, AIX-adjacent tools, GPU, SPARC, PPC, MIPS, and s390x are high risk.
- String manipulation of global compiler/linker flags can interact badly with user toolchain files.
- Standalone vs LLVM-integrated behavior must remain aligned or tests/builds can silently use the wrong compiler/runtime.

## Test/build signals
- Configure signal: feature probes complete, options are accepted, and platform-specific status/warning messages are sensible.
- Build signal: `include`, `lib`, and `tools` subdirectories build selected runtimes for supported architectures.
- Test signal: when `COMPILER_RT_INCLUDE_TESTS` is enabled, `unittests` and `test` configure and lit can run using the resolved test compiler and output directories.
