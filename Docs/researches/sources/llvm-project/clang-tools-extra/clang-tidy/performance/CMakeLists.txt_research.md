# Research: sources/llvm-project/clang-tools-extra/clang-tidy/performance/CMakeLists.txt

## Purpose
Builds the large clang-tidy performance module static library.

## Important APIs/Data Structures
Lists the checked files plus many other performance checks in `clangTidyPerformanceModule`, with tidy libraries, generated dependencies, and private clang AST/Analysis/Basic/Lex libraries.

## Control Flow
CMake assembles all performance check sources into one static module target and links required clang libraries.

## Dependencies
Depends on LLVM Support/FrontendOpenMP, `clangTidy`, `clangTidyUtils`, `omp_gen`, driver options, and clang AST matcher/analysis libraries.

## Integration Points
Integration point for compiling the performance namespace checks into clang-tidy.

## Risks
Risks include source-list drift as checks are added/removed and missing libraries for analysis-heavy checks.

## Test/Build Signals
Build signal is successful `clangTidyPerformanceModule` target; tests depend on this module being linked and registered elsewhere.
