# Research: sources/llvm-project/clang-tools-extra/clang-tidy/openmp/OpenMPTidyModule.cpp

## Purpose
Registers OpenMP-specific clang-tidy checks.

## Important APIs/Data Structures
Uses `ClangTidyModule`, `ClangTidyCheckFactories`, static module registry registration, and `OpenMPModuleAnchorSource`.

## Control Flow
`addCheckFactories` registers `openmp-exception-escape` and `openmp-use-default-none`; static initialization publishes the module.

## Dependencies
Depends on core clang-tidy module headers and the two OpenMP check headers.

## Integration Points
Integration point is clang-tidy check discovery for the OpenMP namespace.

## Risks
Risk is registration/name drift or the module object not being linked.

## Test/Build Signals
Build/test signals include module anchor linkage and clang-tidy recognizing both OpenMP check names.
