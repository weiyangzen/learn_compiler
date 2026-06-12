# Research: sources/llvm-project/clang-tools-extra/clang-tidy/bugprone/BugproneTidyModule.cpp

Purpose
- Defines and registers the clang-tidy `bugprone` module, mapping user-visible check names to check classes.
- Acts as the central integration point for all bugprone checks in this directory, including every check in this work item.

Important APIs/data structures
- Includes `../ClangTidy.h`, `../ClangTidyModule.h`, and many bugprone check headers.
- Defines local `BugproneModule : ClangTidyModule` and overrides `addCheckFactories()`.
- Uses `ClangTidyCheckFactories::registerCheck<T>()` for each check.
- Uses `ClangTidyModuleRegistry::Add<bugprone::BugproneModule>` and `BugproneModuleAnchorSource` for static registration/link anchoring.

Control flow
- At static initialization, registry object `X` registers the module under `bugprone-module`.
- When clang-tidy asks the module for factories, `addCheckFactories()` registers every check name/class pair.
- There is no per-AST logic here; this file only wires checks into clang-tidy.

Dependencies
- Depends on all included check headers and clang-tidy module/factory infrastructure.
- Linker anchoring depends on the volatile `BugproneModuleAnchorSource` symbol.

Integration points
- Must stay synchronized with `CMakeLists.txt`: every registered check implementation must be compiled into `clangTidyBugproneModule`.
- Check names here define the external command-line/API identifiers users enable in `.clang-tidy` configs.

Risks
- Duplicate or malformed registration entries can break compilation or expose wrong names; this file visibly contains a duplicated string line near `MultiLevelImplicitPointerConversionCheck`, which should be scrutinized in full builds.
- Missing includes or mismatched CMake entries surface as build failures, not runtime failures.
- Renaming a check here is user-visible and compatibility-sensitive.

Test/build signals
- Primary signal is building `clangTidyBugproneModule` and running clang-tidy check-list tests.
- Integration tests should confirm each check name appears and can be enabled.
