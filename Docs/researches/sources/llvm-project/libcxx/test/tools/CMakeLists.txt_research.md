# Research: sources/llvm-project/libcxx/test/tools/CMakeLists.txt

## Purpose
Connects libc++ test tools into the CMake build and conditionally enables clang-tidy checks only for Clang-based compilers.

## Important APIs/Data Structures
LIBCXX_TEST_TOOLS_PATH parent-scope variable and add_subdirectory(clang_tidy_checks).

## Control Flow
CMake sets the tools output path, checks CMAKE_CXX_COMPILER_ID, returns early for non-Clang, and otherwise includes the clang_tidy_checks subdirectory.

## Dependencies
Depends on CMake, a Clang compiler identity, and the child CMakeLists in clang_tidy_checks.

## Integration Points
Integrated with libc++ test infrastructure so lit can locate generated test tools/plugins in the build tree.

## Risks
Non-Clang builds intentionally skip clang-tidy tests. Mis-set compiler IDs can silently disable or enable unsupported tool builds.

## Test/Build Signals
Configure-time STATUS messages and presence/absence of the clang_tidy_checks target are the build signals.
