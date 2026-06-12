# Research: sources/llvm-project/clang-tools-extra/clangd/fuzzer/CMakeLists.txt

## Purpose
This CMake file defines the `clangd-fuzzer` target used for fuzzing clangd's LSP handling. It keeps the target available for oss-fuzz and standalone dummy-main builds.

## Important APIs/data structures
It sets `LLVM_LINK_COMPONENTS` to `FuzzerCLI` and `Support`, invokes `add_llvm_fuzzer(clangd-fuzzer clangd-fuzzer.cpp DUMMY_MAIN FuzzerClangdMain.cpp)`, and links clang and clangd libraries through `clang_target_link_libraries` and `target_link_libraries`.

## Control flow
CMake configures LLVM fuzzer support, builds the fuzz target from `clangd-fuzzer.cpp`, uses `FuzzerClangdMain.cpp` as a dummy main when libFuzzer is not linked, and links required frontend, tooling, formatting, daemon, include-cleaner, and support libraries.

## Dependencies
The target depends on LLVM fuzzer CMake helpers, `FuzzerCLI`, `Support`, Clang basic/format/frontend/sema/tooling libraries, `clangDaemon`, `clangIncludeCleaner`, and `clangdSupport`.

## Integration points
The target integrates clangd fuzzing into LLVM's fuzzer infrastructure and oss-fuzz. The dummy main lets developers run corpus inputs locally without libFuzzer.

## Risks
Link lists must stay aligned with `clangd-fuzzer.cpp` and transitive clangd dependencies. Removing or renaming the target can affect oss-fuzz even if it appears unused locally.

## Test/build signals
Successful generation and linking of `clangd-fuzzer` are the build signals. Runtime signals include running corpus files through the dummy main or libFuzzer without crashes, hangs, or sanitizer findings.
