# Research: sources/llvm-project/clang-tools-extra/CMakeLists.txt

## Purpose
This top-level CMake file configures the clang-tools-extra subproject, options, tests, documentation, and tool subdirectories.

## Important APIs/data structures
It sets `LLVM_SUBPROJECT_TITLE`, includes CMake modules, defines options for clang-tidy analyzer and query checks, clang tools tests under Valgrind, docs, and clangd, and adds many tool/test subdirectories.

## Control flow
CMake configures global options, starts the umbrella lit suite when tests are included, adds tool subdirectories, conditionally adds docs and clangd, then adds common tests and unittests before ending the umbrella suite.

## Dependencies
It depends on LLVM/Clang CMake infrastructure, threading availability for clangd, and subdirectories for each tool.

## Integration points
This is the build entry point for extra Clang tools within the monorepo.

## Risks
Options here affect broad build surface. Disabling threads disables clangd by default through `CMAKE_DEPENDENT_OPTION`.

## Test/build signals
Successful configuration creates clang-tools-extra tool targets and, when enabled, `check-clang-tools`.
