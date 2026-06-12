# Research: sources/llvm-project/clang-tools-extra/clangd/CMakeLists.txt

## Purpose
`clangd/CMakeLists.txt` defines the clangd build configuration, including feature options, generated files, the `clangDaemon` static library, linked dependencies, and subdirectories.

## Important APIs/data structures
- Options include `CLANGD_BUILD_XPC`, `CLANGD_DECISION_FOREST`, `CLANGD_MALLOC_TRIM`, `CLANGD_TIDY_CHECKS`, `CLANGD_BUILD_DEXP`, and `CLANGD_ENABLE_REMOTE`.
- `configure_file()` generates `Features.inc`.
- `COMPLETIONMODEL_SOURCES` optionally includes generated decision-forest model code.
- `add_clang_library(clangDaemon STATIC ...)` lists clangd source files, including `AST.cpp` and `ASTSignals.cpp`.
- `clang_target_link_libraries()` and `target_link_libraries()` attach Clang, LLVM, clang-tidy, include-cleaner, and support dependencies.

## Control flow
CMake sets include directories, chooses platform defaults, canonicalizes boolean options, configures feature headers, conditionally generates completion model sources, builds `clangDaemon`, links optional tidy checks, and adds tool, indexer, remap, test, benchmark, XPC, fuzzer, and remote-index subdirectories based on options.

## Dependencies
The file depends on LLVM/Clang CMake macros, generated OpenMP and driver option targets, clangd support libraries, clang-tidy, include-cleaner, optional gRPC support, and platform checks.

## Integration points
This is the top-level build entry for clangd's daemon library and subordinate tools/tests. It determines whether clangd links all clang-tidy checks and whether remote index or XPC support is built.

## Risks
Option order matters: `CLANGD_ENABLE_REMOTE` is canonicalized before its option declaration appears later, so cache/default handling must be understood in the broader CMake context. Enabling decision forest generates large sources that may stress toolchains. Linking all tidy checks increases dependency and rebuild cost.

## Test/build signals
CMake configure, `clangDaemon` build, and optional `CLANG_INCLUDE_TESTS` subdirectories are the primary signals. Feature-specific builds should toggle decision forest, tidy checks, remote index, XPC, Linux fuzzer, and dexp options.
