# Research: sources/llvm-project/clang-tools-extra/clang-tidy/google/CMakeLists.txt

## Purpose
Builds the Google style clang-tidy module clangTidyGoogleModule from the listed source files and link dependencies.

## Important APIs/Data Structures
CMake declares targets: `clangTidyGoogleModule`; sources: `AvoidNSObjectNewCheck.cpp`, `AvoidThrowingObjCExceptionCheck.cpp`, `AvoidUnderscoreInGoogletestNameCheck.cpp`, `DefaultArgumentsCheck.cpp`, `ExplicitMakePairCheck.cpp`, `FloatTypesCheck.cpp`, `FunctionNamingCheck.cpp`, `GlobalNamesInHeadersCheck.cpp`, `GlobalVariableDeclarationCheck.cpp`, `GoogleTidyModule.cpp`, `IntegerTypesCheck.cpp`, `OverloadedUnaryAndCheck.cpp`, `TodoCommentCheck.cpp`, `UpgradeGoogletestCaseCheck.cpp`, `UsingNamespaceDirectiveCheck.cpp`; linked/dependent libraries: `FrontendOpenMP`, `Support`, `clangTidy`, `clangTidyMiscModule`, `clangTidyModernizeModule`, `clangTidyReadabilityModule`, `clangTidyUtils`, `omp_gen`, `ClangDriverOptions`, `clang_target_link_libraries`, `clangAST`, `clangASTMatchers`, `clangBasic`, `clangLex`.

## Control Flow
CMake sets LLVM components, calls `add_clang_library`, lists sources, adds link libraries/dependencies, and then calls `clang_target_link_libraries` for private clang libraries.

## Dependencies
Build dependencies are the listed LLVM components, generated targets, and clang libraries: `FrontendOpenMP`, `Support`, `clangTidy`, `clangTidyMiscModule`, `clangTidyModernizeModule`, `clangTidyReadabilityModule`, `clangTidyUtils`, `omp_gen`, `ClangDriverOptions`, `clang_target_link_libraries`, `clangAST`, `clangASTMatchers`, `clangBasic`, `clangLex`.

## Integration Points
Integrates the `google` directory into the LLVM/clang-tools-extra build so the module registry object and check implementations are linked together.

## Risks
Source lists and module registrations must stay in sync; missing link libraries can compile individual files but fail module linkage or check discovery.

## Test/Build Signals
Build signal is successful construction and linkage of the `google` clang-tidy module, followed by check-list discovery for the registered checks.
