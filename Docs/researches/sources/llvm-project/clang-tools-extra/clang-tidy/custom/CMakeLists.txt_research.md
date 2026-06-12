# Research: sources/llvm-project/clang-tools-extra/clang-tidy/custom/CMakeLists.txt

## Purpose
Builds the query-based custom clang-tidy module clangTidyCustomModule from the listed source files and link dependencies.

## Important APIs/Data Structures
CMake declares targets: `clangTidyCustomModule`; sources: `CustomTidyModule.cpp`, `QueryCheck.cpp`; linked/dependent libraries: `FrontendOpenMP`, `support`, `clangQuery`, `clangTidy`, `clangTidyBugproneModule`, `clangTidyMiscModule`, `clangTidyModernizeModule`, `clangTidyPerformanceModule`, `clangTidyReadabilityModule`, `clangTidyUtils`, `omp_gen`, `ClangDriverOptions`, `clang_target_link_libraries`, `clangAnalysis`, `clangAST`, `clangASTMatchers`, `clangBasic`, `clangDynamicASTMatchers`, `clangFrontend`, `clangLex`.

## Control Flow
CMake sets LLVM components, calls `add_clang_library`, lists sources, adds link libraries/dependencies, and then calls `clang_target_link_libraries` for private clang libraries. The custom module is conditionally guarded by `CLANG_TIDY_ENABLE_QUERY_BASED_CUSTOM_CHECKS`.

## Dependencies
Build dependencies are the listed LLVM components, generated targets, and clang libraries: `FrontendOpenMP`, `support`, `clangQuery`, `clangTidy`, `clangTidyBugproneModule`, `clangTidyMiscModule`, `clangTidyModernizeModule`, `clangTidyPerformanceModule`, `clangTidyReadabilityModule`, `clangTidyUtils`, `omp_gen`, `ClangDriverOptions`, `clang_target_link_libraries`, `clangAnalysis`, `clangAST`, `clangASTMatchers`, `clangBasic`, `clangDynamicASTMatchers`, `clangFrontend`, `clangLex`.

## Integration Points
Integrates the `custom` directory into the LLVM/clang-tools-extra build so the module registry object and check implementations are linked together.

## Risks
Source lists and module registrations must stay in sync; missing link libraries can compile individual files but fail module linkage or check discovery.

## Test/Build Signals
Build signal is successful construction and linkage of the `custom` clang-tidy module, followed by check-list discovery for the registered checks.
