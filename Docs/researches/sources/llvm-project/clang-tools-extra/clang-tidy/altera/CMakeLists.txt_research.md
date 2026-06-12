# Research: sources/llvm-project/clang-tools-extra/clang-tidy/altera/CMakeLists.txt

## Purpose
builds the `altera` clang-tidy module library and declares its source, link, and generated-target dependencies.

## Important APIs/Data Structures
- `add_clang_library(clangTidyAlteraModule STATIC`
- `AlteraTidyModule.cpp`
- `IdDependentBackwardBranchCheck.cpp`
- `KernelNameRestrictionCheck.cpp`
- `SingleWorkItemBarrierCheck.cpp`
- `StructPackAlignCheck.cpp`
- `UnrollLoopsCheck.cpp`
- `clangTidy`
- `clangTidyUtils`
- `ClangDriverOptions`
- `clang_target_link_libraries(clangTidyAlteraModule`
- `clangAnalysis`
- `clangAST`
- `clangASTMatchers`

## Control Flow
CMake sets LLVM components, lists the module sources, links clang-tidy support libraries, and attaches private clang libraries required by the module. The source list is the build-time counterpart to module registration.

## Dependencies
Build dependencies listed here include `clangTidy`, `clangTidyUtils`, `ClangDriverOptions`, `clangAnalysis`, `clangAST`, `clangASTMatchers`, `clangBasic`, `clangLex`.

## Integration Points
Integrated by clang-tools-extra CMake as the `altera` module library. It must stay synchronized with source files and module registration.

## Risks
stale source or dependency lists can break partial builds or leave checks unlinked.

## Test/Build Signals
Build signals are successful CMake configure, module library compilation, and a linked clang-tidy binary containing every registered check in the module.
