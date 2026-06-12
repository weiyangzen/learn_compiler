# Research: sources/llvm-project/clang-tools-extra/clang-tidy/ClangTidyModule.cpp

## Purpose
`ClangTidyModule.cpp` implements the check-factory container and default module options behavior.

## Important APIs/Data Structures
`ClangTidyCheckFactories::registerCheckFactory()`, `createChecks()`, `createChecksForLanguage()`, and `ClangTidyModule::getModuleOptions()` are the important APIs. The factory map stores check-name-to-constructor functions that return `std::unique_ptr<ClangTidyCheck>`.

## Control Flow
Modules register factories by name. `createChecks()` instantiates every enabled check. `createChecksForLanguage()` additionally constructs a candidate and calls `isLanguageVersionSupported()` before keeping it. The base `getModuleOptions()` returns an empty option set.

## Dependencies
It depends on `ClangTidyModule.h`, `ClangTidyCheck.h`, context filtering, and language options held by `ClangTidyContext`.

## Integration Points
This implementation is used by all module registration files, `ClangTidyASTConsumerFactory`, option discovery, and default-options merging.

## Risks
Duplicate check names are overwritten via `insert_or_assign`, so module authors must avoid unintended collisions. `createChecksForLanguage()` constructs checks before language gating, so constructors should tolerate unsupported language modes and defer language-specific AST assumptions.

## Test/Build Signals
Build signals include successful registration of templated check factories. Runtime tests should verify enabled-check filtering, language gating, and default module option propagation.

