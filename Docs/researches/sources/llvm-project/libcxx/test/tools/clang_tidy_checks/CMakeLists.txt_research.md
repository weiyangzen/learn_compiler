# Research: sources/llvm-project/libcxx/test/tools/clang_tidy_checks/CMakeLists.txt

## Purpose
Builds the libc++ clang-tidy plugin used by tests after validating a compatible Clang development package.

## Important APIs/Data Structures
Saved LLVM_DIR/Clang_DIR cache handling, find_package(Clang ${CMAKE_CXX_COMPILER_VERSION}), clangTidy target adjustments, try_compile checks, SOURCES list, cxx-tidy MODULE target, .plugin suffix.

## Control Flow
The configure flow saves package dirs, finds matching Clang, restores dirs, strips clangTidy transitive interface libs, adds include/options, verifies headers and libstdc++ C++20 support, then builds cxx-tidy from all check sources.

## Dependencies
Depends on CMake, clangTidy target, Clang/LLVM include dirs, try_compile, C++20-capable standard library, and all clang_tidy_checks sources.

## Integration Points
The resulting plugin is consumed by libc++ lit tests for custom lint checks over libc++ headers.

## Risks
Clang library ABI mismatch can crash clang-tidy; this file tries to prevent that. Sanitizer flags are disabled for clangTidy to avoid incompatible linkage.

## Test/Build Signals
Configure STATUS messages indicate disabled/enabled reasons. Build signal is successful cxx-tidy module creation and dependency on cxx-test-depends.
