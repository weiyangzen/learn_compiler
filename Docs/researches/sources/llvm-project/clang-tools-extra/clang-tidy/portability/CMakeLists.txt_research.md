# Research: sources/llvm-project/clang-tools-extra/clang-tidy/portability/CMakeLists.txt

## Purpose
This CMake file describes how the `portability` clang-tidy component is compiled and linked. It is build-system glue rather than runtime checking logic, but it is the integration point that selects sources and library dependencies. The file is 32 lines long in this checkout.

## Important APIs/data structures
- defines clang library target `clangTidyPortabilityModule`
- links clang target `clangTidyPortabilityModule`
- adds library dependencies for `clangTidyPortabilityModule`
- uses dependency `clangTidy`
- uses dependency `clangTidyUtils`
- uses dependency `clangAST`
- uses dependency `clangASTMatchers`
- uses dependency `clangBasic`
- uses dependency `clangLex`
- uses dependency `clangTooling`
- builds source `AvoidPragmaOnceCheck.cpp`
- builds source `NoAssemblerCheck.cpp`
- builds source `PortabilityTidyModule.cpp`
- builds source `RestrictSystemIncludesCheck.cpp`

## Control flow
- defines clang library target `clangTidyPortabilityModule`
- links clang target `clangTidyPortabilityModule`
- adds library dependencies for `clangTidyPortabilityModule`
- uses dependency `clangTidy`
- uses dependency `clangTidyUtils`
- uses dependency `clangAST`
- uses dependency `clangASTMatchers`
- uses dependency `clangBasic`
- uses dependency `clangLex`
- uses dependency `clangTooling`
- builds source `AvoidPragmaOnceCheck.cpp`
- builds source `NoAssemblerCheck.cpp`
- CMake evaluates the listed source files and libraries to wire this component into the clang-tools-extra build.

## Dependencies
- depends on Clang AST matcher APIs for pattern detection.
- defines clang library target `clangTidyPortabilityModule`
- links clang target `clangTidyPortabilityModule`
- adds library dependencies for `clangTidyPortabilityModule`
- uses dependency `clangTidy`
- uses dependency `clangTidyUtils`
- uses dependency `clangAST`
- uses dependency `clangASTMatchers`
- uses dependency `clangBasic`
- uses dependency `clangLex`
- uses dependency `clangTooling`

## Integration points
- integrates the listed sources into the build graph and declares the libraries needed by downstream targets.

## Risks
- missing or stale source/dependency entries can cause link failures or checks silently absent from the built module.

## Test/build signals
- this research was limited to `sources/llvm-project/clang-tools-extra/clang-tidy/portability/CMakeLists.txt` and did not inspect external tests or unlisted project files.
- build signal comes from CMake target/source/dependency declarations in this file.
