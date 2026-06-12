# Research: sources/llvm-project/clang-tools-extra/clang-tidy/cert/CMakeLists.txt

## Purpose
Builds the static `clangTidyCERTModule` library.

## Important APIs/data structures
Uses `set(LLVM_LINK_COMPONENTS)`, `add_clang_library`, `LINK_LIBS`, `DEPENDS`, and `clang_target_link_libraries`.

## Control flow
CMake compiles `CERTTidyModule.cpp`, links required tidy modules and utility libraries, declares OpenMP/driver option dependencies, and links clang AST/matcher/basic/lex libraries privately.

## Dependencies
Depends on support and FrontendOpenMP components, clangTidy core, bugprone/concurrency/google/misc/modernize/performance/readability modules, and clang AST support libraries.

## Integration points
This is the build entry point that makes the CERT module's static registry anchor available to clang-tidy binaries.

## Risks
Missing linked modules would produce unresolved check symbols or absent registrations; dependency names must stay synchronized with included check headers.

## Test/build signals
Successful CMake configuration and library compilation are the primary build signals; module-level tests should load `cert-*` checks.
