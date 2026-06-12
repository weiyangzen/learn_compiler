# Research: sources/llvm-project/clang-tools-extra/clang-tidy/boost/CMakeLists.txt

## Purpose
builds the `boost` clang-tidy module library and declares its source, link, and generated-target dependencies.

## Important APIs/Data Structures
- `add_clang_library(clangTidyBoostModule STATIC`
- `BoostTidyModule.cpp`
- `UseRangesCheck.cpp`
- `UseToStringCheck.cpp`
- `clangTidy`
- `clangTidyUtils`
- `omp_gen`
- `ClangDriverOptions`
- `clang_target_link_libraries(clangTidyBoostModule`
- `clangAST`
- `clangASTMatchers`
- `clangBasic`
- `clangLex`

## Control Flow
CMake sets LLVM components, lists the module sources, links clang-tidy support libraries, and attaches private clang libraries required by the module. The source list is the build-time counterpart to module registration.

## Dependencies
Build dependencies listed here include `clangTidy`, `clangTidyUtils`, `omp_gen`, `ClangDriverOptions`, `clangAST`, `clangASTMatchers`, `clangBasic`, `clangLex`.

## Integration Points
Integrated by clang-tools-extra CMake as the `boost` module library. It must stay synchronized with source files and module registration.

## Risks
stale source or dependency lists can break partial builds or leave checks unlinked.

## Test/Build Signals
Build signals are successful CMake configure, module library compilation, and a linked clang-tidy binary containing every registered check in the module.
