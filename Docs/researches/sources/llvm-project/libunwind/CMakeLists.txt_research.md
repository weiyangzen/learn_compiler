# Research: sources/llvm-project/libunwind/CMakeLists.txt

## Purpose
This top-level CMake file configures the libunwind runtime project: options, output/install paths, platform feature flags, compiler/link flags, tests/docs, and subdirectories.

## Important APIs/Data Structures
It defines many cache options such as `LIBUNWIND_ENABLE_SHARED`, `LIBUNWIND_ENABLE_STATIC`, `LIBUNWIND_ENABLE_THREADS`, `LIBUNWIND_IS_BAREMETAL`, `LIBUNWIND_USE_FRAME_HEADER_CACHE`, and install toggles. It sets flag lists (`LIBUNWIND_C_FLAGS`, `LIBUNWIND_CXX_FLAGS`, `LIBUNWIND_COMPILE_FLAGS`, `LIBUNWIND_LINK_FLAGS`) and output/install directories.

## Control Flow
Configuration rejects MSVC, selects a lit test config, validates shared/static choices, detects MIPS FP ABI, includes helper modules, probes compiler/system support via `config-ix`, appends flags and definitions based on options, then adds include, src, docs, and test subdirectories as enabled.

## Dependencies
The file depends on LLVM common CMake utilities, runtimes CMake modules, `HandleLibunwindFlags`, `config-ix`, `HandleLibC`, and several CMake feature-check modules.

## Integration Points
It drives `include/CMakeLists.txt` and `src/CMakeLists.txt`, producing headers and shared/static unwind libraries. It also creates `unwind-test-depends` for the test suite.

## Risks
Many compile definitions must stay consistent with `__libunwind_config.h` and source conditionals. Cross-compilation and bare-metal builds are sensitive to flag checks and linker behavior, especially `-funwind-tables` and `--unwindlib=none`.

## Test/Build Signals
CMake configure success is the first signal. Building `unwind`, `install-unwind`, and optional libunwind tests validates the option/flag wiring.
