# Research: sources/llvm-project/clang-tools-extra/clang-tidy/cert/CERTTidyModule.cpp

## Purpose
Defines the CERT clang-tidy module, registering CERT guideline check names as aliases for checks from bugprone, concurrency, misc, modernize, performance, and readability modules.

## Important APIs/data structures
Contains `CertErr33CCheckedFunctions`, `cert::CERTModule`, `addCheckFactories()`, `getModuleOptions()`, `ClangTidyModuleRegistry::Add`, and `CERTModuleAnchorSource`.

## Control flow
Static registration creates `cert-module`. During factory setup, `addCheckFactories()` maps CERT names to concrete check classes. `getModuleOptions()` supplies CERT-specific default options such as `cert-err33-c.CheckedFunctions`, `cert-err33-c.AllowCastToVoid`, and `cert-oop54-cpp.WarnOnlyIfThisHasSuspiciousField=false`.

## Dependencies
Includes many check headers, including listed bugprone and concurrency headers, and clang-tidy module infrastructure.

## Integration points
Provides alias integration for listed checks such as throwing static initialization, unchecked string conversion, unhandled self-assignment, unsafe functions, unused return value, and thread cancel type.

## Risks
Alias option defaults must match CERT guidance; missing linked modules or renamed check classes would break registration. The long regex string is maintenance-sensitive.

## Test/build signals
Build signals come from `clangTidyCERTModule` in the listed CMake file; tests should verify check names appear and module options override native defaults.
